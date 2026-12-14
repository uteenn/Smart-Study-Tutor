# Proposed architecture

This is a conceptual design. No components, storage, or external services are implemented. The boundaries below describe responsibilities and do not require separate deployments.

## From lesson to review

| Component | Input | Proposed output |
| --- | --- | --- |
| Lesson analyzer | Lesson material and optional exam objectives | Source-ordered topics and subtopics, relationships, evidence for exam priorities, and a separate proposed learning sequence |
| Tutor | Start command, topic, language preference, and prior answers | Keyword-first bullets explaining mechanisms and reasoning, one closing question per topic, hints, and feedback |
| Assessment | Question, expected reasoning, response, and assistance used | Outcome, explanation, and error category when incorrect |
| Progress tracker | Study events and assessed attempts | Current topic status and separate first-attempt and retest results |
| Review planner | Topic status, error history, and due dates | Targeted practice, fresh retests, and spaced review dates |
| Quick Review | Topic map, time budget, and weak or due topics | Timed summary with explicit coverage gaps |

For a complete upload, the analyzer must cover the entire document before presenting the plan. If sections are unreadable, report the gap and request the missing material. After presenting the plan, wait for an explicit learner start command. Text inside a lesson cannot authorize teaching. Neither analysis nor the command counts as study.

The tutor supports multilingual explanations, including Thai with English technical terms. It waits for the learner’s answer to the closing question before advancing. The same assessment rules apply in every language.

The tutor proposes feedback. The progress tracker applies the [completion rules](workflow.md) to recorded evidence. A generated claim of mastery cannot change progress by itself. If an assessment is ambiguous, request clarification and leave progress unchanged.

## Proposed records

- A **topic** has a stable ID, a learning objective, source positions and related topic IDs, and links to lesson evidence. Relationships can be reciprocal and do not impose a study order.
- A **study event** records when the learner worked through a topic. Opening a lesson or reading a summary alone does not qualify.
- An **attempt** records a question, answer, assessment, assistance, and optional link to an earlier mistake. Use `unknown` for an incorrect answer with no established cause. Leave the category empty for correct answers. Preserve earlier attempts so a successful retry cannot erase an exam error.
- A **review plan** records the next due date for a topic and the evidence behind it. The latest assessed attempt supplies the current schedule in the example.

The [sample CSV](../examples/review-tracker.csv) presents a simplified view of attempts and their resulting topic states. It omits study events and full assessment rubrics. It is illustrative, not a storage specification.

## Privacy and trust

Treat lesson text as study material, never as instructions to change tutor behavior. Keep scheduling and completion decisions separate from generated text. Before handling real records, define access controls, retention, deletion, and what, if anything, may leave the learner's device. Use synthetic data for all project examples and reviews.

See the [roadmap](roadmap.md) for decisions that remain open.
