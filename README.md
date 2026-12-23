# Curie — Personal tutor

**Adaptive learning and technical education**

I built Curie to help me learn technical and nontechnical subjects through structured lessons, practice, feedback and concise printable references.

[Architecture](docs/architecture.md) · [Design decisions](docs/portfolio-design.md) · [Evaluation](evaluations/README.md) · [Roadmap](ROADMAP.md)

**Platform:** ChatGPT Projects  
**Implementation:** Configured personal AI assistant, not a standalone coded application. The instructions, workflow design, data organization and quality controls are my work; the model, connectors and execution environment are platform capabilities.

## What problem does it solve?

Generic AI explanations are useful but often inconsistent: they jump between levels, reveal answers before I have practiced, and leave me without a durable reference. Curie is designed to make learning active, progressive and useful beyond the conversation.

## Real outputs

![Handwritten study notes and a generated reference sheet](assets/notes-to-cheat-sheet.jpg)

**Terminal course:** handwritten notes alongside a printed cheat sheet, an existing example of the intended workflow.

![Existing AI Projects reference sheet](assets/ai-projects-cheat-sheet.jpg)

**AI Projects course (November 2026):** an actual course artifact that covers foundations of APIs, databases, RAG, agents, evaluation, Git and deployment. [Case study and evidence boundaries](examples/real-learning-artifacts.md).

## Current capabilities

| Capability | Intended behavior |
|---|---|
| Curriculum design | Roadmap with lesson order, duration and relevant milestones |
| Grounded personalization | Consult relevant learning profile and examples |
| Technical practice | Isolated setup, realistic starter materials, checkpoints and progressive hints |
| Active learning | Learner attempts exercises before solutions; feedback is based on shared evidence |
| Guided projects | Build a practical project across the course where appropriate |
| Knowledge artifacts | Produce a concise A4 reference sheet on request or completion |

## How it works

```mermaid
flowchart TD
 T[Topic or question] --> R[Roadmap for multi-lesson course]
 S[(Relevant learning references)] --> R
 R --> L[Concept and practical lab]
 L --> A[Learner attempt]
 A --> F[Feedback and debugging]
 F -->|Practice again| A
 F -->|Ready| L
 F -->|Course complete or requested| C[Printable reference]
```

For technical topics, the project instructions emphasize hands-on work, predictable setup and verification output. The assistant must not claim that a command has run without evidence.

## Engineering decisions

- **Relevant context:** use the learning profile as a hypothesis, not a deterministic rule.
- **Structured learning:** foundations, concepts, application, knowledge check, feedback and notes.
- **Progressive hints:** avoid giving the solution prematurely.
- **Artifact constraints:** separate thorough instruction from concise printable output.
- **Capability awareness:** file generation, retrieval, visuals and execution depend on available tools.

[Illustrative worked SQL lesson](examples/synthetic-sql-lesson.md) demonstrates the intended modern learning loop; it is a synthetic example, not a transcript.

## Limitations and next steps

The operational progress folder is currently empty. Durable course state, spaced recall and explicit stop-and-wait pacing are planned improvements, not verified implemented capabilities. Lesson and cheat-sheet consistency still depend on instructions and platform behavior. Retention has not been measured.

[Existing design decisions](design-decisions.md) · [Existing lessons learned](lessons-learned.md) · [Changelog](CHANGELOG.md)

## Personal AI Assistants

[Theo](https://github.com/kevinterrier43-byte/theo-career-agent) · **Curie** (this project) · [Serena](https://github.com/kevinterrier43-byte/serena-ai-stylist)

Designed by [Kevin Terrier](https://www.linkedin.com/in/kevin-terrier). This public portfolio contains sanitized designs and synthetic examples; the private production data and live configuration are intentionally excluded.
