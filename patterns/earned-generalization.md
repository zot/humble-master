---
name: Earned Generalization
tags: design, writing, development, refactoring, simplification
summary: Generalizations must be earned through concrete instances first — premature abstraction wastes effort on things that will likely be thrown out. The criterion is pertinence, not resemblance: a duplicate is a question rather than a defect, and factoring two identical blocks that belong to different concerns welds unrelated things to one definition, against which every later change to either must be negotiated. Pertinence is relative to a concern, so fix what you are doing with them before asking whether they are the same thing. And reuse is instrumental, never the goal — correctness and maintainability are what you are buying, reuse is one way to buy them and sometimes works against them, which is precisely why the generalization must be earned. Mostly bites in refactoring and modification, where the duplication is in front of you and countable; its dual is earned specialization, which guards the split and mostly bites in design.
---

# Earned Generalization

@connection: [[pertinence]] is the criterion this measures — things belong together when they pertain to one another. This pattern is the discipline about when to act on it in the merge direction.
@connection: [[earned-specialization]] is the dual — it guards the split where this guards the merge, and it mostly bites in design where this mostly bites in refactoring.
@connection: [[simple-dom]] is a worked instance of both, including three failed attempts to reduce the merge/split call to a rule.
@connection: [[blurry-first]] is the same instinct upstream: leave the edges undefined until concrete work forces them.

The progression: prototype → reify → ferment → library. Code (and ideas) have
to earn factoring. Premature factoring wastes effort on things that will likely
be thrown out anyway.

## Pertinence — the criterion, and what you are waiting to see

"Wait for instances" says *when* to look. It does not say what you are looking
for, and the answer is the whole of it:

> **Reusable code groups together things that pertain to each other.**

Not things that resemble each other. Duplication is the *prompt* to look, never
the justification — two blocks can be textually identical and belong to entirely
different concerns, and factoring them together welds two unrelated things to one
definition, so that every later change to either must be negotiated against the
other. That is the cost people forget, because it does not arrive until the second
change.

So the question at a factoring is not *how alike are these?* but **do these pertain
to one another?** — are they the same idea appearing twice, or two ideas that
happen to have converged on the same shape this week.

## Reuse is instrumental, never the goal

**Correctness and maintainability are what you are buying.** Reuse is one way to
buy them — often an excellent one, since one definition can only be wrong in one
place and only needs fixing once — but it is a means, and it can work against both
ends when the things joined do not pertain.

This is exactly why generalization has to be *earned* rather than assumed. If reuse
were terminal, DRY would be a law and every duplicate a defect. It is not: a
duplicate is a **question**, and the answer is sometimes "leave it alone."

## Pertinence is wider than factoring

It is also the criterion for what-goes-with-what in **design** — which fields live on
which type, which cluster is a subobject, which operations group, whether you want a
builder here. That surface, the ravioli-code overcorrection it invites, and the
guidelines that catch it now live in [[pertinence]]. This pattern keeps only the
merge-side use: what you are waiting to see before you factor.

## Pertinence is relative to a concern

Two things pertain to each other *with respect to what you are doing with them*,
never intrinsically — which is why an argument about factoring that never names the
concern is two people comparing different things.

Mail and HTTP messages pertain at the envelope: control line, headers of the same
shape, blank line, body. Their *bodies* do not pertain at all — one holds markdown,
the other HTML. Same pair, opposite answers, decided entirely by which layer the
work is at. Fix the concern before asking whether the instances are the same thing.

## The Development Pattern

1. **Prototype** — make it work for one case
2. **Reify** — turn it into actual design and code
3. **Ferment** — if it seems general, let it sit. Wait for reuse.
4. **Library** — after several different sites have used it, factor it out

## Applied to Writing

The first post was the prototype — Daneel works for coding. The second post
earns the generalization by building a second instance (poker). The concept
"narrative alignment" only gets named because it's been demonstrated twice,
not because someone thought of it abstractly.

Option A for the post structure follows this pattern: start with the concrete
case (poker), let the theory emerge from the evidence. Don't lead with the
abstraction.

## Applied to Narrative Alignment Itself

Daneel was the prototype. The poker persona is the second instance. If both
work, "narrative alignment" earns its name. If we'd tried to write a grand
theory before testing a second domain, that would be premature factoring.

## Note: pertinence moved out

**Resolved 2026-08-16 (Bill's call): pertinence has its own file, [[pertinence]].** It
was recorded here first because this is what "earned" measures, and it outgrew the host
the same day — it turned up in three unrelated contexts (his refactoring talk, a parser
merge/split argument, and object design), and only the first is really about factoring
duplicated code.

The argument for keeping them together had been that a criterion and the discipline of
applying it pertain to each other. True, and not enough: the design surface pertains to
*neither* of the earned patterns, so keeping it here made this file the wrong home for
most of it. The pattern applied to itself, and it split.
