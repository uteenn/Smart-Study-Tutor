# Planned learning workflow

This walkthrough uses synthetic data. The dates and intervals illustrate one possible policy.

## 1. Plan the lesson

Identify objectives, group related concepts, and order prerequisites. For example, study multiplication before equivalent fractions, then use equivalence to compare fractions. Mark exam emphasis only when supported by the supplied objectives. Ask about missing scope instead of predicting exam questions.

## 2. Teach and check

Explain one idea with a worked example. Ask the learner to explain why the method works. If the answer reveals a gap, give one hint and wait. After assistance, ask a fresh question without hints. See the [draft tutor prompt](../prompts/tutor.md).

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

### Reading the tracker

Each row is one assessed attempt. Dates use YYYY-MM-DD. The latest row for a topic gives its current status and next review date.

- `attempt_id` uniquely identifies a row. `topic_id` groups related attempts. `retest_of` points to the original error on a retest and is otherwise empty.
- `kind` distinguishes exam, retest, and review. `attempt_date` records when the learner answered.
- `question`, `answer`, and `expected` capture the task and reasoning. `assisted` records whether help was used on that question.
- `result` is correct or incorrect. For incorrect answers, use `error_type` to distinguish conceptual misunderstanding, procedural mistakes, calculation slips, or misreading. Leave it empty for correct answers.
- `status` shows the resulting topic state. `next_review` gives the next planned practice date.

Report correct answers over assessed attempts separately for each kind. Here the exam score stays 0/1, the retest is 1/1, and review is 1/1. Show assistance alongside scores. Small samples cannot establish a trend.

## 4. Schedule the next check

For this example, revisit a mistake the next day, check again three days after independent recovery, then seven days after another independent success. An assisted answer calls for another independent check before extending the interval. Actual intervals remain open for evaluation.

## 5. Prepare under time pressure

For a ten-minute Quick Review, spend two minutes outlining every objective, five on weak topics and common errors, and three on recall questions. Include key terms, rules, and one representative example per priority topic. Flag anything skipped. A summary alone never completes a topic.
