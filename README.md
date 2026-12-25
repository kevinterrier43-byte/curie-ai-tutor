# Curie — Personal tutor

**Adaptive learning and technical education**

I built Curie to help me systematically acquire, understand and apply knowledge through structured teaching, hands-on practice, feedback and concise printable references.

[Architecture](docs/architecture.md) · [Design decisions](docs/portfolio-design.md) · [Evaluation](evaluations/README.md) · [Roadmap](ROADMAP.md)

**Platform:** ChatGPT Projects and Google Drive project sources  
**Implementation:** Configured personal AI assistant, not a standalone coded application. The instructions, instructional workflow design, data organization and quality controls are my work; the model, connectors and execution environment are platform capabilities.

## What problem does it solve?

A generic AI can explain a concept, but it does not necessarily know how I learn, what I have actually understood, or when to let me practice independently. Curie turns a topic into a structured learning experience, adapting to demonstrated understanding while keeping practical application and long-term retention as objectives.

## See it in action

[Real lesson: Applied AI Engineering](examples/real-lesson-applied-ai-engineering.md) — seven screenshots from Lesson 6 on information retrieval, RAG and AI memory, including interactive visualizations, a hands-on Python lab and a knowledge check.

[Illustrative SQL course and worked lesson](examples/synthetic-sql-lesson.md) — from a topic request to a course roadmap, hands-on lab, feedback and a concise reference, using fictional data.

### Real learning artifacts

![Handwritten Terminal study notes and a generated printable reference sheet](assets/notes-to-cheat-sheet.jpg)

**Terminal course:** handwritten notes alongside the generated cheat sheet, illustrating how detailed learning becomes a durable reference.

![Existing AI Projects reference sheet](assets/ai-projects-cheat-sheet.jpg)

**AI Projects course (November 2026):** an actual course artifact covering foundations of APIs, databases, RAG, agents, evaluation, Git and deployment. [Case study and evidence boundaries](examples/real-learning-artifacts.md) · [Additional output examples](examples/README.md).

## Current capabilities

| Capability | Responsibility |
|---|---|
| Curriculum and lesson design | Plan a topic from fundamentals, with ordered lessons, estimated durations and milestones |
| Contextual personalization | Consult relevant learning references and adapt to the learner's demonstrated understanding |
| Hands-on technical instruction | Provide isolated setup guidance, realistic starter materials, labs and verification checkpoints |
| Interactive learning | Use platform-rendered visualizations, interactive demonstrations and knowledge checks where supported |
| Active learning and feedback | Ask the learner to attempt work and share evidence; teach reasoning and debugging rather than just provide answers |
| Guided projects | Build toward a practical end project through lesson milestones where appropriate |
| Knowledge artifacts | Produce a concise, visually organized A4 reference at course completion or on request |

[Public instruction summary](instructions/public-instructions.md)

## Data architecture and governance

I separated Curie's Google Drive data into distinct instruction, reference and operational areas, each with different responsibilities.

| Data layer | Access policy | Purpose |
|---|---|---|
| **Instructions** | User-maintained configuration | Teaching approach, lesson format and quality requirements |
| **Reference Data** | Read-only for Curie | Learning profile, study materials and examples of preferred notes and cheat sheets |
| **Operational Data** | Writes permitted within scope | Intended location for course progress, knowledge gaps and review state |

The separation keeps the teaching methodology and learner reference material distinct from evolving course state. In particular, learning assessments are treated as starting hypotheses, not fixed rules, and the tutor adapts to actual learner feedback.

The Operational Data folder is currently empty; a structured, persistent progress tracker is planned rather than implemented. These are instruction-level boundaries, not independently enforced permission systems. See [architecture and state boundaries](docs/architecture.md).

## Architecture concepts

Three focused views of Curie's instructional workflow. These diagrams are conceptual; the private instruction set and underlying learning records are intentionally omitted.

### Architecture concept 01: Context-aware curriculum design

```mermaid
flowchart TD
 T[Topic or learning goal] --> R[Design progressive course roadmap]
 I[(Teaching instructions)] --> R
 P[(Relevant learner references)] --> R
 R --> L[Structured lesson]
 L --> C[Check demonstrated understanding]
 C -->|Ready to progress| N[Next lesson]
 C -->|Knowledge gap| A[Adapt explanation or practice]
 A --> L
 N --> L
```

Curie uses a topic as its entry point and plans a foundations-first course, then adapts the lesson sequence and depth to evidence from the learner rather than presuming mastery.

| Engineering principle | Application in Curie |
|---|---|
| Context engineering | Select relevant learning preferences and prior course context |
| Workflow orchestration | Structure lessons, practice and project milestones into a progressive roadmap |
| Adaptive decision-making | Adjust explanations and practice in response to demonstrated understanding |
| State awareness | Maintain continuity within the available course context without assuming cross-chat memory |
| Source authority | Treat instruction files as teaching guidance and learning assessments as hypotheses |

**Examples:** [Course planning](examples/synthetic-sql-lesson.md#1-course-roadmap) · [Real lesson roadmap](examples/real-lesson-applied-ai-engineering.md#1-lesson-structure-and-progress).

### Architecture concept 02: Evidence-based hands-on learning

```mermaid
flowchart TD
 L[Technical lesson and objective] --> S[Isolated environment and lab setup]
 S --> P[Practice task]
 P --> A[Learner attempts task]
 A --> E[Share code, output or errors]
 E --> C{Evidence of understanding?}
 C -->|Knowledge gap| F[Feedback and progressive hints]
 F --> A
 C -->|Ready| M[Advance to next milestone]
```

For technical topics, curated materials, expected outputs and learner evidence make the learning loop practical and verifiable. The tutor aims to teach debugging, not simply replace the learner's work.

| Engineering principle | Application in Curie |
|---|---|
| Reproducibility | Isolated environments, starter data and verification checkpoints |
| Human-in-the-loop | Learner runs the work, attempts exercises and supplies evidence |
| Evidence-based evaluation | Feedback tied to the learner's actual response, code or output |
| Iterative refinement | Explain knowledge gaps and support another attempt |
| Capability awareness | Never assume a command ran or claim an artifact was generated without evidence |
| Safety by design | Flag risky commands and version-sensitive setup before proceeding |

**Examples:** [Hands-on lab](examples/synthetic-sql-lesson.md#2-hands-on-lab) · [Feedback loop](examples/synthetic-sql-lesson.md#3-learner-attempt-and-feedback) · [Real interactive lab](examples/real-lesson-applied-ai-engineering.md#3-hands-on-lab-and-live-demonstration).

### Architecture concept 03: Knowledge artifact synthesis

```mermaid
flowchart TD
 L[Course concepts and study notes] --> S[Select recall and application essentials]
 R[(Reference sheet examples)] --> S
 U[User requests reference] --> S
 S --> F[Organize into compact reference]
 F --> A[A4 printable artifact]
 A --> V[User reviews and refines]
```

Curie separates in-depth instruction from the compact reference used after learning. It uses sample notes and cheat sheets as style guidance, but the goal is to preserve what is useful for recall and application rather than reproduce the entire course.

| Engineering principle | Application in Curie |
|---|---|
| Separation of concerns | Detailed instruction and concise artifacts serve different purposes |
| Context grounding | Relevant course content and existing notes inform the reference |
| Output constraints | A4 format, readable hierarchy and focused content |
| Reusability | Durable references support later recall and practical application |
| Human review | Learner reviews generated references; layout and completeness may require refinement |

**Examples:** [Synthetic reference excerpt](examples/synthetic-sql-lesson.md#4-compact-reference) · [Real lesson study notes](examples/real-lesson-applied-ai-engineering.md#5-study-notes-and-retention) · [Real learning artifacts](examples/real-learning-artifacts.md).

## Engineering decisions

- **Structured but adaptive learning:** consistent lesson structure without sacrificing depth or treating a learner profile as a deterministic rule.
- **Learner ownership:** favor active attempts, questions and feedback over delivering solutions prematurely.
- **Scoped continuity:** use available context from the current course; do not assume knowledge carried over from unrelated subjects.
- **Artifact design:** optimize the learning session for understanding and the final reference for retrieval and practical use.
- **Truthful execution:** ground current facts and report capability or source limitations instead of fabricating evidence.

### Assistant identity and interaction design

Giving Curie a name was an intentional human-centered design decision, shared across my Personal AI Assistants:

- **Human-centered experience:** as Curie became more context-aware and personalized, I wanted it to feel like interacting with a knowledgeable tutor who understands me, rather than operating a piece of software.
- **Voice interaction:** a recognizable name makes it natural to address or refer to the assistant during spoken conversations.
- **Product identity:** a distinct, memorable identity helps establish a coherent experience and a foundation for evolving the assistant into a product others could use.

## Evidence and iteration

Curie grew from structured topic lessons and printable references in November 2026 into more detailed technical setup, labs, guided projects and debugging workflows in December. The repository includes real study artifacts and historical [design decisions](design-decisions.md) and [lessons learned](lessons-learned.md). These document practical experience, not a measured improvement in retention or learning speed.

[Changelog](CHANGELOG.md)

## Reliability and next steps

[Evaluation scenarios](evaluations/README.md) specify behavior around lesson structure, feedback, sources, execution claims and artifacts. They have not yet been run as a formal suite.

The current tutor relies on natural-language instructions and available course context. Explicit stop-and-wait pacing, spaced recall, cross-chat progress persistence, a coded progress tracker and deterministic cheat-sheet generation are proposed improvements. The [measurement plan](docs/measurement-plan.md) covers knowledge-check accuracy, exercise completion, retention and learning progress; no results are claimed.

### From dogfooding to more testable learning

I actively dogfood Curie in my own studies. The physical notes and generated references already in this repository illustrate how the tutor is used in that workflow. A next step is to supplement the instruction-driven assistant with more predictable coded components and evaluate learning over time.

## Personal AI Assistants

[Theo](https://github.com/kevinterrier43-byte/theo-career-agent) · **Curie** (this project) · [Serena](https://github.com/kevinterrier43-byte/serena-ai-stylist)

Designed by [Kevin Terrier](https://www.linkedin.com/in/kevin-terrier). This public portfolio contains sanitized designs and synthetic examples; the private production data and live configuration are intentionally excluded.
