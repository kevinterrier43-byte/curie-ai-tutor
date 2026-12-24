# Design decisions and trade-offs

- **Foundations-first and adapted practice:** explain why before abstract syntax. Learning preferences are hypotheses, not fixed classifications; adjust to the learner's demonstrated understanding.
- **Separated data responsibilities:** keep user-maintained teaching instructions and read-only reference material distinct from operational records. The operational folder is designed for progress and gap tracking but is currently empty.
- **Hands-on mode:** reproducible environments, realistic labs, starter assets and debugging checkpoints should make the learner do work rather than read explanations passively.
- **Delayed solutions:** ask for an attempt before revealing a solution, unless the learner requests it. Explicit stop-and-wait enforcement and hint limits are proposed improvements, not independently enforced controls.
- **Printable artifact:** concise reference sheets are useful after practice but do not prove mastery. Keep instruction thorough and optimize the reference separately for recall.
- **Known limitation:** images or screenshots can be unavailable, so conditional visuals and truthful fallback are proposed.
- **Known limitation:** course continuity currently relies on available context; structured progress and spaced review are proposed.
- **Measurement:** the planned study metrics cover knowledge-check accuracy, exercise completion, later retention and progress. No results are claimed yet.

See [historical design decisions](../design-decisions.md) and the [architecture](architecture.md).
