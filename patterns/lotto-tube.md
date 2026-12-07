---
name: Lotto Tube
tags: agentic, event-loop, blocking, CLI, foundational
summary: A blocking CLI command that pops one work item from an application's event stream — the agent runs it in a loop to pull tasks
---

# Lotto Tube

A CLI command that blocks until the application has work for the
agent. The agent runs it in a loop: call, wait, receive, process,
repeat. The command is the tube — it sits there until a ball pops
up.

## The Shape

The application churns with activity — events, requests, state
changes. The lotto tube command connects the agent to that stream
one item at a time:

```
Agent                  Lotto Tube              Application
  |                        |                       |
  |-- run command -------->|                       |
  |                        |-- block (waiting) --->|
  |                        |                       | (churning...)
  |                        |                       | (event!)
  |                        |<-- JSON event --------|
  |<-- stdout + exit ------|                       |
  |                                                |
  | (process event)                                |
  |                                                |
  |-- run command again -->|                       |
  |                        |-- block (waiting) --->|
  ...
```

## Properties

- **Blocking, not polling.** The command blocks on the server
  side (long-poll, channel read, file watch). No sleep loops,
  no wasted cycles.
- **One *event* per invocation.** The command returns one event
  (or a batch), then exits. The agent decides what to do before
  asking for the next one. This is deliberate — it gives the
  agent a decision point between every item.
- **The agent's loop is event-to-event, never poll-to-poll.**
  Server-side long-poll timeouts, transient connection failures,
  port changes, and other infrastructure noise are absorbed
  *inside* the command (see Internal Resilience below). The agent
  only ever sees a real event on stdout, or a catastrophic-exit
  code (e.g. 52) meaning "the application is gone for good and
  you should stop." It never re-runs the command on an
  empty/timeout result, because empty results never reach it. (One
  deliberate exception for cache-bearing consumers — an explicit
  *keepalive* return that paces the consumer's wakes; see "The
  cache-TTL caveat" below. A keepalive is not a bare empty: it
  carries "ask again.")
- **Structured payload on stdout.** The event is structured
  data. JSON is fine when the consumer is a script that
  programmatically dispatches; **markdown is preferred when an
  AI agent itself reads the output** (see Baby Food). The
  newsletter `wait` / `pull` commands emit a markdown work-item
  block — runId, kind, tab list as bullets — because the agent
  is the consumer. A `tee` to JSON for an automation hook is a
  separate concern.

## Keepalive timeouts: an LLM consumer can't block forever

The "absorb timeouts internally, never surface an empty result"
property above assumes a consumer that **blocks for free** — a shell
script, a daemon thread. An LLM agent does not block for free. It runs
into **two deadlines**, and the keepalive window must sit under the
*tighter* of them:

1. **Prompt-cache TTL** (Anthropic's ~5 min). While the consumer waits
   on the tube, its cache ages out; block past the TTL and the next wake
   pays a full uncached re-read — slow and expensive, every time.
2. **The harness's foreground-command auto-background threshold**
   (Claude Code's ~120s default). A blocking tube call that runs longer
   gets *detached*, which **ends the consumer's foreground turn**. For a
   top-level agent that's survivable (it's re-invoked when the detached
   call returns). For a **subagent it's worse**: a detached call ends
   the subagent's turn, and the harness reports that turn `completed` —
   so a supervisor watching the subagent sees a "completion" on every
   loop cycle and can't tell it from a real exit. (It also can't read
   the detached output without an extra `cat`, and the subagent may not
   auto-resume.)

So **a keepalive timeout is a default ingredient of the tube, not an
afterthought** — and for a subagent that must stay in one continuous
turn, the foreground threshold (the tighter, ~120s) is the binding one,
not the cache TTL. The tube blocks at most a keepalive window under that
bound and, if no real event arrived, returns a **keepalive signal**:
"nothing yet — ask again." The consumer reads it inline, stays in its
turn, and re-runs. Work still piles up server-side meanwhile; the
keepalive only paces the consumer.

This looks like the empty/timeout result the pattern told you to never
surface — but it isn't, and the difference is the whole game:

- A **bare** empty/timeout (`""`) is ambiguous; a weak consumer reads
  it as "done" and stops. That's the failure the absorb-internally rule
  exists to prevent.
- A **keepalive** is an explicit instruction that ends, like every
  event, in "ask again." Make the tube a **uniform crank handle**:
  every return — event or keepalive — says "do this, then call me
  again"; only a distinct *stop* return (catastrophic exit, or a
  deliberate done-signal) says stop. There is no ambiguous empty to
  misread, so the keepalive is safe where a bare timeout is not.

The infinite-block tube (absorb everything, surface only real events)
is then the **special case** for free-to-block consumers. The general
case — any consumer that pays to wait — wants the bounded keepalive,
sized to stay foreground.

(Learned the hard way: ark's `recall next` shipped as a pure
infinite-block lotto-tube. Run as a Haiku **subagent**, its blocking
`next` got auto-backgrounded, which ended the subagent's turn — and the
orchestrator got a `completed` beat per loop cycle and stormed,
respawning duplicates on top of a live agent. The fix wasn't the cache
TTL (a continuous foreground turn stays warm by activity) — it was
sizing the keepalive (~90s) under the ~120s foreground threshold so
`next` returns inline and the subagent never yields its turn. ark
migration `recall-next-keepalive`.)

## Consumer-Side Patterns

The agent has two ways to run the tube; both work, choice depends
on whether the agent's session is dedicated to consuming this
tube or has other concurrent responsibilities.

### Inline blocking

The agent runs the tube via a blocking shell call, handles the
result inline, then runs the next blocking call. Trivially
satisfies "always read output" — the output IS the next Bash
result, never abandoned. Best fit when the agent session is
dedicated to consuming this tube (e.g., a sidecar subagent
whose only purpose is the loop).

### Background task with notification

The agent runs the tube as `Bash(..., run_in_background=true)`,
goes idle, and is notified by the harness when the task
completes. Reads the output, handles, then starts a fresh
background task. Best fit when the agent has other concurrent
work — interactive responsiveness or other event loops — that
should not block on the tube.

**Discipline for the background-task style: ALWAYS read the
output file immediately on task completion.** Do not assume the
task timed out without checking. Failing to read means silently
dropping any events that arrived. (The inline-blocking style
satisfies this by construction; the discipline only matters
when notifications and reads are separate steps.)

## Long-running consumers

A consumer that runs many cycles in a single process accumulates
context. The transcript grows. Eventually the model reads more
history than fits — or simply becomes slower and more expensive
per turn than it should.

The lotto-tube pattern itself is silent about consumer lifetime;
it just defines the per-event handoff. For *long-running*
consumers, see the **[Sublooper](sublooper.md)** pattern — a
supervisor parent respawns a fresh consumer subagent each time
the previous one exits on a self-recycle signal (context limit
hit, etc.). The two patterns compose: lotto tube is the inner
mechanism, sublooper is the outer.

A short-lived consumer (one Task spawn, processes a queue,
exits) doesn't need a sublooper. A daemon-style consumer that
runs across many fires does.

## Prototype: `ark ui event`

```bash
# Agent runs this in a loop (background task)
Bash({cmd} event, run_in_background=true)

# Returns JSON: [{"app":"app-console","event":"select","name":"contacts"}]
#   when a real event arrives.
# Returns exit code 52 if the application has shut down for good
#   (agent stops looping).
# It does NOT return an empty array on timeout — internal long-poll
#   timeouts re-poll silently inside the command.
```

The agent reads the output, handles the event (which may involve
reading design docs, invoking skills, modifying code), then
restarts the listener.

## Internal Resilience

The tube presents a clean "one event per invocation" interface to
the agent, but internally it has a retry spine. The original
implementation (frictionless `.ui/mcp event`):

```bash
while true; do
    out="$(curl -s "http://127.0.0.1:$port/wait?timeout=120")"
    status=$?
    if [ -n "$out" ]; then
        # Server reconfigured or transient — re-read port, retry
        if echo "$out" | grep -q '"server_reconfigured"'; then
            sleep 1
            port=$(cat "$dir/mcp-port")
            continue
        fi
        echo "$out"   # real event — emit and exit
        break
    elif [ $status != 0 ]; then
        # Connection failed — server may have restarted
        sleep 1
        port=$(cat "$dir/mcp-port")
        continue
    fi
    # Empty body, status 0 = clean long-poll timeout → loop, don't exit
done
```

Note the empty/timeout case: the loop neither breaks nor errors —
it falls through and re-polls. Three classes of noise stay inside
the tube:

1. **Long-poll timeout** — server replied with no events; re-poll.
2. **Connection failure** — server restarting or briefly
   unreachable; sleep, re-read port, re-poll.
3. **Server reconfiguration** — port changed; re-read port,
   re-poll.

The agent never sees any of these. It only ever wakes for a real
event, or for a hard exit code that means "stop looping."

## Why Not a Persistent Connection?

WebSockets, gRPC streams, and stdin pipes all maintain a
persistent connection. The lotto tube deliberately breaks the
connection between events because:

1. **Decision point.** The agent processes event N before
   requesting event N+1. With a stream, events pile up
   and the agent falls behind.
2. **Crash recovery.** If the agent crashes mid-processing,
   the next invocation picks up fresh. No reconnection logic.
3. **Tool compatibility.** Claude Code's `Bash` tool runs
   commands and reads their output. A blocking command that
   returns JSON fits this interface perfectly. A persistent
   stream doesn't.

## Design Checklist

When building a lotto tube:

- [ ] Command blocks server-side (long-poll or channel), not
      client-side (sleep)
- [ ] Returns structured JSON on stdout — only when a real event
      arrives
- [ ] Server-side long-poll timeout absorbed *inside* the command
      (re-poll silently); the agent never sees an empty result
- [ ] Connection failures absorbed inside the command (sleep,
      re-read port, retry); the agent never sees them
- [ ] Distinct catastrophic-exit code (e.g. 52) for "application is
      shut down for good" so the agent stops looping
- [ ] Only one listener at a time (enforced server-side)
- [ ] Server-side long-poll timeout long enough to avoid churn,
      short enough to detect server death (~120s)
- [ ] For a cache-bearing (LLM) consumer: a bounded **keepalive
      timeout** under the *tighter* of the prompt-cache TTL and the
      harness foreground auto-background threshold (the latter binds a
      subagent that must stay in one turn), returning an explicit "ask
      again" signal (uniform crank handle) — never a bare empty. The
      infinite-block form is only for free-to-block consumers.

## Relationship to Other Patterns

- **[Sidecar Agent](sidecar-agent.md)** — the lotto tube is the
  delivery mechanism. The sidecar agent runs the tube in a
  loop, receives work items, and delegates to subagents for
  processing.
- **[Sublooper](sublooper.md)** — when the consumer is long-
  running, the sublooper supervises it across context-lifecycle
  resets. Lotto tube is the inner mechanism; sublooper is the
  outer.

## Origin

Genesis: **Frictionless**. The pattern was first forced into
existence by Frictionless's UI event loop (`{cmd} event`, run in a
background Bash and restarted on completion) — a blocking pop that
keeps the agent conversational while it waits. `ark listen` and
`ark heartbeat` are later members of the same family.

The generalized form is **`ark luhmann next`**: the orchestrator tube
draining curation tasks, directives, and keepalives on one clock. Ark's
Luhmann bridge (#35, 2026-07-14) closes the loop by routing the
*original* Frictionless UI events back through `ark luhmann next`, so
the birthplace and the generalization become one tube. The
generalization earned its keep by turning its own origin into a special
case of itself.
