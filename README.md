# Smart Study Tutor

Smart Study Tutor is an open-source project for AI-powered personalized learning, exam preparation, and intelligent review.

**Phase 1 is documentation only.** The repository contains a design, a draft tutor prompt, and a synthetic review tracker. All application features are planned. There is no software to install or run yet.

## Planned learning experience

| Feature | What the learner would do |
| --- | --- |
| Lesson Analysis | Preview the whole lesson in source order, including subtopics, connections, evidence for exam priorities, and a suggested study sequence. |
| AI Tutor | Start the lesson on command. Get keyword-first bullet points explaining how and why in a preferred language, including Thai with English technical terms. |
| Socratic Method | Answer one comprehension question at the end of each topic before moving on. Try hints and apply the concept independently. |
| Progress Tracking | Complete a topic by studying it and demonstrating understanding independently. |
| Exam Tracker | Inspect incorrect answers, mark causes as unknown when evidence is insufficient, and compare results over time. |
| Review & Retest | Revisit the cause of a mistake and try a different problem. |
| Spaced Repetition | Return to topics at intervals that reflect recent performance. |
| Quick Review | Cover the exam scope within a time budget, with extra attention to weak areas. |

## Walk through the design

Start with the [learning workflow](docs/workflow.md). Follow the equivalent fractions example in the [synthetic tracker](examples/review-tracker.csv), then use the [draft tutor prompt](prompts/tutor.md) to rehearse the exchange manually.

The [architecture](docs/architecture.md) explains who decides when a topic is complete. The [roadmap](docs/roadmap.md) lists proposed milestones and open decisions.

## Contributing

Read the [contribution guide](CONTRIBUTING.md) before submitting changes. Use synthetic examples only. Keep personal information, secrets, and private study records out of the repository.

Released under the [MIT License](LICENSE).
