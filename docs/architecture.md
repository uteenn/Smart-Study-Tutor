# Proposed architecture

This is a conceptual design. No components, storage, or external services are implemented. The boundaries below describe responsibilities and do not require separate deployments.

## From lesson to review

| Component | Input | Proposed output |
| --- | --- | --- |
| Lesson analyzer | Lesson material and optional exam objectives | Ordered topic map with prerequisites, related topics, and evidence for exam priorities |
| Tutor | Topic, prior answers, and learning goal | Short teaching steps, questions, hints, and feedback |
| Assessment | Question, expected reasoning, response, and assistance used | Outcome, explanation, and error category when incorrect |
| Progress tracker | Study events and assessed attempts | Current topic status and separate first-attempt and retest results |
| Review planner | Topic status, error history, and due dates | Targeted practice, fresh retests, and spaced review dates |
| Quick Review | Topic map, time budget, and weak or due topics | Timed summary with explicit coverage gaps |

The tutor proposes feedback. The progress tracker applies the [completion rules](workflow.md) to recorded evidence. A generated claim of mastery cannot change progress by itself. If an assessment is ambiguous, request clarification and leave progress unchanged.

## Proposed records

- A **topic** has a stable ID, a learning objective, prerequisite IDs, and links to lesson evidence. Flag cycles for review before suggesting a sequence.
- A **study event** records when the learner worked through a topic. Opening a lesson or reading a summary alone does not qualify.
- An **attempt** records a question, answer, assessment, assistance, and optional link to an earlier mistake. Preserve earlier attempts so a successful retry cannot erase an exam error.
- A **review plan** records the next due date for a topic and the evidence behind it. The latest assessed attempt supplies the current schedule in the example.

The [sample CSV](../examples/review-tracker.csv) presents a simplified view of attempts and their resulting topic states. It omits study events and full assessment rubrics. It is illustrative, not a storage specification.

## Privacy and trust

Treat lesson text as study material, never as instructions to change tutor behavior. Keep scheduling and completion decisions separate from generated text. Before handling real records, define access controls, retention, deletion, and what, if anything, may leave the learner's device. Use synthetic data for all project examples and reviews.

See the [roadmap](roadmap.md) for decisions that remain open.
