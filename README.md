# Smart Study Tutor

Smart Study Tutor is an open-source project for AI-powered personalized learning, exam preparation, and intelligent review.

**Phase 1 is documentation only.** The repository contains a design, a draft tutor prompt, and a synthetic review tracker. All application features are planned. There is no software to install or run yet.

## Planned learning experience

| Feature | What the learner would do |
| --- | --- |
| Lesson Analysis | See how topics connect, which prerequisites come first, and where the exam puts emphasis. |
| AI Tutor | Study one step at a time with short explanations built around key terms. |
| Socratic Method | Explain reasoning, try hints, and apply a concept to a fresh question. |
| Progress Tracking | Complete a topic by studying it and demonstrating understanding independently. |
| Exam Tracker | Inspect incorrect answers, classify mistakes, and compare results over time. |
| Review & Retest | Revisit the cause of a mistake and try a different problem. |
| Spaced Repetition | Return to topics at intervals that reflect recent performance. |
| Quick Review | Cover the exam scope within a time budget, with extra attention to weak areas. |

## Walk through the design

Start with the [learning workflow](docs/workflow.md). Follow the equivalent fractions example in the [synthetic tracker](examples/review-tracker.csv), then use the [draft tutor prompt](prompts/tutor.md) to rehearse the exchange manually.

The [architecture](docs/architecture.md) explains who decides when a topic is complete. The [roadmap](docs/roadmap.md) lists proposed milestones and open decisions.

## Contributing

Read the [contribution guide](CONTRIBUTING.md) before submitting changes. Use synthetic examples only. Keep personal information, secrets, and private study records out of the repository.

Released under the [MIT License](LICENSE).
