# Architecture
## Runtime
ChatGPT Project with teaching instructions, lesson format and relevant Drive references. Generation of files, images and code depends on host tools.
| Layer | Responsibility |
|---|---|
| Instructions | Course planning, lesson shape, accuracy, hands-on practice |
| Reference | Learning profile, sample study notes, sample cheat sheets |
| Operational | Intended location for course progress; currently empty |
| Learner | Attempts, code/output evidence, feedback and decisions |
## Intended state model (proposed)
Topic -> roadmap -> current lesson/part -> learner attempt -> feedback -> completion -> review queue.
Persist progress only with an explicit save action; never assume cross-chat continuity. See [sample progress](../schemas/sample-progress.json).
## Reproduction
Use example SQL data and a local SQLite database, attempt the exercise before reading the feedback. The public example is an illustrative test fixture, not evidence that Curie achieved a measured outcome.
