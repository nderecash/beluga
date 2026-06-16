# Beluga — Roadmap

The current prototype is a heuristic, template-driven draft. It exists to make the design
concrete and to be iterated on. Likely next steps, roughly in order:

## Near term
- Replace template prompts with a language-model call per prompt slot, so prompts are
  specific to the actual idea text rather than generic.
- Let the user save kept cards into a running "context notes" panel for the brainstorm.
- Add a free-text "what I'm assuming" field so origin context is captured in the user's own
  words, not inferred.

## Medium term
- **Retrieval-backed context.** Pull real, sourced facts for the target context (market
  size, key regulations, available grants, local alternatives) and show the source on each
  card, so prompts are checkable, not confident guesses.
- Lens weighting: let the user say which dimensions matter most for this idea.
- Lightweight session export (PDF / markdown) to take into a pitch or team review.

## Longer term
- Program mode: a facilitator (e.g. at Demola or a founder school) seeds the target context
  once, and every international team gets consistent, program-specific prompting.
- Feedback loop: track which prompts led to a kept insight vs. an instant discard, and tune.

## Explicitly out of scope
- Scoring or ranking ideas. Beluga stays a lens, not a judge.
- Asserting facts about a nationality or culture. Origin context is always user-supplied.
