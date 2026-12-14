# Planned learning workflow

This walkthrough uses synthetic data. The dates and intervals illustrate one possible policy.

## 1. Plan the lesson

Read the entire uploaded lesson before presenting a plan. If any part is unreadable, ask for it before proceeding. For example, a synthetic two-section handout could produce this analysis.

| Source order | Topic | Subtopics in source order |
| --- | --- | --- |
| §1 | Equivalent fractions | Equal shares, scaling |
| §2 | Comparing fractions | Common denominators, ordering |

- **Relationship** — Comparing fractions in §2 uses equivalent forms from §1.
- **Exam priority** — The handout’s final exam objective says “Justify equivalent forms.” Prioritize scaling and its explanation. Without evidence, report that priorities are unknown.
- **Suggested sequence** — Equal shares → scaling → common denominators → ordering. Keep the original outline visible even if the learner chooses another order.

Stop here. Wait for an explicit command such as “Start §1” or “เริ่ม” (start). An upload, language choice, or plan edit does not start teaching.

## 2. Teach and check

Teach in the learner’s preferred language, including Thai explanations with English technical terms. Lead with the keyword. Use concise bullets with enough detail to explain the mechanism and why it works. Use definitions, arrows, tables, or formulas when helpful.

End each topic with one comprehension question and wait for the answer before continuing. If the answer reveals a gap, give one hint and wait. After assistance, ask a fresh question without hints. See the [draft tutor prompt](../prompts/tutor.md).

| Topic status | Evidence |
| --- | --- |
| Not started | No study or assessment yet |
| In progress | Study or a correct answer alone, or a correct answer with help before completion |
| Needs review | An incorrect assessment requires follow-up |
| Complete | Study followed by a correct independent application with sound reasoning |

An unresolved error takes priority over ordinary study progress. After an error, revisit the concept and require a fresh independent retest to clear it. A later error reopens a complete topic. A due date alone does not revoke completion.

## 3. Record and repair mistakes

In the [example tracker](../examples/review-tracker.csv), the learner has already studied equivalent fractions.

1. **A01** — The learner claims 3/5 is equivalent to 1/3, believing that adding the same number preserves value. The tutor compares the two values and revisits scaling.
2. **A02** — On a fresh retest the learner independently converts 3/4 to 6/8 and explains the common factor. The topic becomes complete.
3. **A03** — A later independent review confirms the reasoning. The next interval grows.
4. **A04** — The learner gives an incorrect fraction without showing any work. Record `unknown`, reopen the topic, and ask how the learner got the answer. Review the concept and require a fresh independent retest even if the cause remains unknown.

### Reading the tracker

Each row is one assessed attempt. Dates use YYYY-MM-DD. The latest row for a topic gives its current status and next review date.

- `attempt_id` uniquely identifies a row. `topic_id` groups related attempts. `retest_of` points to the original error on a retest and is otherwise empty.
- `kind` distinguishes exam, retest, and review. `attempt_date` records when the learner answered.
- `question`, `answer`, and `expected` capture the task and reasoning. `assisted` records whether help was used on that question.
- `result` is correct or incorrect. For incorrect answers, use `error_type` to distinguish conceptual misunderstanding, procedural mistakes, calculation slips, or misreading only when supported by evidence. Never guess. Use `unknown` when the answer is clearly wrong but the cause is unclear. If correctness itself is unclear, ask for clarification and leave progress unchanged. Leave the field empty for correct answers.
- `status` shows the resulting topic state. `next_review` gives the next planned practice date.

Report correct answers over assessed attempts separately for each kind. Here the exam score stays 0/1, the retest is 1/1, and review is 1/2. Show assistance alongside scores. Small samples cannot establish a trend.

## 4. Schedule the next check

For this example, revisit a mistake the next day, check again three days after independent recovery, then seven days after another independent success. An assisted answer calls for another independent check before extending the interval. Actual intervals remain open for evaluation.

## 5. Prepare under time pressure

For a ten-minute Quick Review, spend two minutes outlining every objective, five on weak topics and common errors, and three on recall questions. Include key terms, rules, and one representative example per priority topic. Flag anything skipped. A summary alone never completes a topic.
