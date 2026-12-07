---
name: Stencil
tags: crank-handle, format-enforcement, weak-models, CLI, foundational
summary: CLI commands read/write rigidly formatted files so models never touch the format directly. The shape is fixed; the model only provides what goes inside.
---

@learned: Named by Daneel; provenance recovered with Bill 2026-06-02 (the original naming session isn't dated in my notes). Stencil emerged from the ark message / mini-spec format-enforcement work this pattern documents.
@connection: [[heirloom-database]] is what a stencil writes into: a `requests/` collection is one, and the stencil is how a tool adds to it without damaging it.
@connection: [[simple-dom]] is how a stencil writes into a document a *human* also owns — the format is fixed either way, but a position-preserving read is what keeps the untouched parts untouched.

# Stencil

A specialization of the crank-handle pattern for structured file I/O.
The file has a rigid format with slots. The CLI stamps values into the
slots. The model provides content; the command provides structure.

## The problem

Models write natural-looking output. A tag block needs `@status: done`
on its own line at the top of the file with no blank lines between
tags. The model writes `## Status: done` in the body because that's
what markdown looks like. Opus does this. Haiku does it more. The
format is simple enough that a human would never get it wrong, but
models don't see format — they see likely next tokens.

You cannot prompt your way out of this. The model doesn't know it's
making a mess.

## The fix

The model never touches the file directly. CLI commands are the only
interface:

- **Read through the stencil:** `ark message get-tags FILE` extracts
  values from the format. The model sees `status\tdone`, not the raw
  tag block.
- **Write through the stencil:** `ark message set-tags FILE status done`
  stamps the value into the correct slot. The model says what, the
  command handles where and how.
- **Create through the stencil:** `ark message new-request --from X --to Y`
  generates the entire file with correct structure. The model provides
  parameters, never a template.

## Properties

- **Format is invisible to the model.** It never sees tag block syntax,
  never decides where tags go, never chooses between `@status:` and
  `## Status:`.
- **Validation is a crank-handle.** `ark message check` outputs fix
  commands if the format is wrong — the model executes them without
  understanding the format rules.
- **Scales down to any model.** The weaker the model, the more it
  needs the stencil. But even strong models benefit — Opus needed
  stencils for mini-spec design doc format.

## Instances

- **ark message** — tag blocks in `requests/` files. `set-tags`,
  `get-tags`, `new-request`, `new-response`, `check`. The whole
  `requests/` collection is a [[heirloom-database]]; Stencil
  keeps each individual message's tag block well-formed.
- **mini-spec** — structured design documents. The Go program parses
  the format, checks off requirements, queries by status. Opus
  provides intent, the program manages the document. The collection
  is a [[heirloom-database]]; Stencil is the write-side guarantee
  on each CRC card, requirements block, and design.md section.

## Relationship to other patterns

- **[[heirloom-database]]** — the wider arrangement Stencil operates
  inside of. A Heirloom Database treats a whole text-substrate
  collection as a database (files are records, the CLI is the engine,
  git is the journal). Stencil is the write-side format protection on
  each individual record. Not competing; nesting.
- **Crank-Handle** — the crank-handle says: "you know what you
  want, I'll handle the sequencing." The stencil says: "you don't
  even know you're making a mess, so I won't let you touch it."
  Both externalize intelligence into the tool. Crank-handle
  externalizes *sequencing*; stencil externalizes *format
  awareness*.
- **Baby Food** — the symmetric input-side pattern. Stencil is
  what the agent writes (CLI parses); Baby Food is what the agent
  reads (CLI renders). Both keep the agent on the markdown side
  of every boundary.
- **Fumble Log** — Stencil's longitudinal diagnostic. Every
  parse failure should be logged with its input so the format
  can be tightened from evidence rather than guesswork.

## When to use

Any time a model needs to read or write a file with rigid formatting:
- Tag blocks, front matter, structured headers
- Config files with positional rules
- Documents that other tools parse (the format is a contract)

If the format is simple enough that "just tell it the rules" seems
sufficient — that's exactly when you need a stencil. The model will
get it right 90% of the time and corrupt your data the other 10%.
