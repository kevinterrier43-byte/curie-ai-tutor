# Architecture

## Runtime

Curie is a configured ChatGPT Project with teaching instructions and relevant Google Drive project sources. File generation, images and code execution depend on the available host tools, not a separate Curie runtime.

| Layer | Responsibility | Access boundary |
|---|---|---|
| Instructions | Teaching methodology, course planning, lesson structure and quality guidance | User-maintained configuration |
| Reference Data | Learning profile, study notes, learning materials and sample references | Read-only for Curie |
| Operational Data | Intended location for evolving progress, knowledge gaps and review state | Writes permitted within scope; folder currently empty |
| Learner | Attempts, code/output evidence, feedback and decisions | Learner-owned work and verification |

The access boundaries describe instruction-level policies, not independently enforced permissions.

## Instructional workflow

A topic triggers a progressive course roadmap and structured lessons, informed by relevant reference material. For technical topics, lesson-level labs, isolated environments, verification checkpoints, learner attempts and feedback build toward guided project milestones. Use available course context to adapt instruction; do not assume mastery or access to unrelated chats.

A printable reference is a separate output intended to support recall and application. It does not establish knowledge retention or exercise completion.

See the [architecture concepts](../README.md#architecture-concepts) and [synthetic SQL example](../examples/synthetic-sql-lesson.md).

## Intended state model (proposed)

Topic -> roadmap -> current lesson/part -> learner attempt -> feedback -> completion -> review queue.

Structured saved progress and spaced retrieval are planned. Persist progress only with an explicit save action once available; never assume durable cross-chat continuity. See [sample progress](../schemas/sample-progress.json).

## Reproduction

Use example SQL data and a local, isolated SQLite database. Attempt the exercise before reading the feedback. The public example is an illustrative test fixture, not an actual session transcript or evidence of measured outcomes.
