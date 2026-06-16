# Beluga — Design notes

This document carries the thinking. The prototype is secondary.

## 1. Framing: a lens, not an oracle

Most "idea helper" tools try to evaluate or improve the idea. Beluga deliberately does
neither. It accepts that the human in a brainstorm is the right person to judge and discard.
Beluga's only job is to make the **invisible context visible** so that judgement is better
informed. This keeps the human in control and avoids the trap of a tool that quietly
imposes one worldview.

## 2. The two-context model

Every idea is evaluated against an implicit context. For an international participant there
are really two:

- **Origin context**: the resources, tools, market behaviour and norms the person grew up
  inside. This is usually invisible *to them* because it feels like "just how things are."
- **Target context**: the market the idea must actually work in. This is invisible because
  they have not lived it long enough.

Beluga's core move is to make **both** explicit and put them side by side, without ranking
one above the other. The origin context is framed as a source of insight (a different
solution pattern, a cheaper workaround, an unmet-need analogy), not as a bias to remove.

## 3. Lenses (dimensions of context)

The draft uses eight lenses. Each is a place where context silently differs:

| Lens | Target-context probe | Origin-context probe |
|------|----------------------|----------------------|
| Market & demand | Who actually wants this here? | Who wanted it where you come from, and why? |
| Regulation & norms | What rules or norms shape this here? | What rules shaped it back home? |
| Resources & tools | What already exists here you can build on? | What did you rely on there that may be missing or different here? |
| Distribution & access | How do people here actually get this? | How was it reached in your context? |
| Funding & support | How is this funded here? | How was it funded or sustained there? |
| User expectations | What do users here expect by default? | What did users expect there? |
| Cultural assumptions | What is assumed normal here? | What did you assume that may not hold here? |
| Existing alternatives | What already solves this here? | What solved it there, that could be adapted? |

## 4. Interaction model

- Input: idea + origin context + target context + selected lenses.
- Output: per lens, two short, dismissible prompt cards.
- The user reads, keeps, or discards each card quickly. Discarding is a first-class action;
  fast discard is the point.
- A kept card can become a note to carry into the next brainstorm round.

## 5. Failure modes this design guards against

- **Stereotyping.** If Beluga *asserted* "in your country, X," it would flatten cultures.
  So it asks ("which are you assuming?") and frames origin context as user-supplied insight,
  not a looked-up fact about a nationality.
- **Dominant worldview.** If it privileged the target market, it would erase the very edge
  an international brings. The two-sided structure is the safeguard.
- **Slowing the brainstorm.** Long, prescriptive output would kill ideation. Prompts are
  short and dismissible by design.
- **False confidence.** Heuristic prompts must not look like verified facts. Production
  prompts should cite sources (see ROADMAP).

## 6. Why this is the right problem

It is fundamental (every cross-context innovation effort hits it), widely recognised
(Demola, accelerators and founder schools all see internationals struggle with local
context), and it has a credible author: someone who has lived both sides and works on the
institutional version of it (COFIRD). The tool is one imperfect attempt, openly framed as a
starting point.
