# Beluga

**A brainstorming companion that voices the context you can't see.**

Beluga, the most vocal of whales, navigates dark and shifting Arctic water by sound.
This tool does the same for early ideas: it voices the context an idea quietly assumes,
both *your own* and the *target market's*, so good ideas stop dying in the blind spots.

> This repository is **design-first**. The goal is to show the thinking, not a finished
> product. The `prototype/` folder is a deliberately small, iterable starting point.

---

## The problem

Innovation programs (hackathons, Demola, accelerators, founder schools) run on fast
ideation. But an idea only works inside a **context**: a market, its rules, the resources
and tools that already exist, what users expect, how things are normally done.

International participants arrive with a *different* context already loaded. Two expensive
failures follow, and I have watched both happen:

1. **A good idea dies** because it silently assumes the wrong context (a resource that
   doesn't exist here, a norm that doesn't apply, a user who behaves differently).
2. **A good idea is discarded too early** because it doesn't *look* like it fits the local
   context, when in fact it could, or because the participant's own context made them
   undervalue it.

Context is normally earned slowly, through lived experience. Brainstorming happens in
hours. **Beluga lives in the gap between those two speeds.**

## Who this is for, and why I built it

I am an international student in Finland. I went through Demola, where teams solve real
problems for Finnish companies, and I have seen capable people miss because they were
reading the wrong context, mine included. I now work on **COFIRD**, a Business Finland
funded Finnish-Indian R&D consortium whose entire purpose is co-creation *across* contexts.
Beluga is the small, personal version of that institutional problem.

---

## What Beluga does

Beluga is **a lens, not a judge.** It does not score or rank ideas. While you brainstorm,
it sheds light from two sources at once and lets you decide.

- **Target context** — what you may not know about where the idea has to live
  (market, regulation, resources, tools, user expectations).
- **Your context** — what you already know from where you come from, treated as an
  **asset**, not a deficit.

It holds neither as dominant. It mostly **asks**, rather than asserts:

- "Have you thought about X? Here that's usually handled through Y."
- "Btw, a resource for this already exists locally, so the gap may be smaller than you think."
- "In your context this works one way; here the equivalent is different. Which are you assuming?"

You keep a holistic picture, and you can discard fast, for the *right* reasons.

## Design principles

1. **Illuminate, don't decide.** Beluga surfaces blind spots; the human ranks and discards.
2. **Two-way context.** The user's background is value to be drawn out, not a handicap to
   be corrected.
3. **Fast and dismissible.** It fits real brainstorming: short prompts, easy to wave away.
4. **Ask more than assert.** This is also a safety rail. Context is offered as a *question
   to check*, never a stereotype to impose. Beluga should never flatten a culture or market
   into a fact. (See `docs/DESIGN.md` for the failure modes this guards against.)

---

## How it works (current draft)

The prototype is intentionally simple and **heuristic**, so the design is visible and easy
to change:

1. You enter an **idea**, your **own context**, and the **target context**.
2. You pick which **lenses** matter (market, regulation, resources, tools, user
   expectations, distribution, funding, cultural assumptions).
3. Beluga generates, for each lens, a pair of dismissible prompt cards: one probing the
   target context, one drawing on your own.

Today these prompts are template-driven. The design is built so that each prompt is a slot
that a retrieval-backed language model can later fill with real, sourced context. See
`docs/ROADMAP.md`.

## Run it

Open `prototype/index.html` in any browser. No build step, no dependencies.

## Repository layout

```
beluga/
  README.md            <- this page (the design)
  prototype/
    index.html         <- draft interactive starting point to iterate on
  docs/
    DESIGN.md          <- extended rationale, interaction model, failure modes
    ROADMAP.md         <- where this goes next
```

## Status

Draft / design exploration. Built as a starting point to iterate on, not a finished tool.

## Author

Moses Nderemani — Tampere, Finland.
