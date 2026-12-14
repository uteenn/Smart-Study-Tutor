# Contributing to Smart Study Tutor

Phase 1 welcomes English documentation, prompt revisions, and synthetic examples. Keep application code and dependencies out of this phase.

## Prepare a change

1. Read the [overview](README.md) and [roadmap](docs/roadmap.md). Start a focused branch from the latest main branch.
2. Describe proposed behavior as planned. Update related documents together when changing terminology or completion rules.
3. Use invented examples from scratch. Never include personal information, credentials, API keys, private tracker exports, or screenshots of real learner records in files, issues, commits, or pull requests.

## Review before opening a pull request

- Follow every changed link from its source file and check filename capitalization.
- Rehearse the [tutor prompt](prompts/tutor.md) against the [workflow](docs/workflow.md). Check full-document coverage, source order, and exam evidence. Verify the pause before teaching and after each topic question. Try Thai with English terms. Check that hints lead to a fresh independent assessment.
- Inspect the [tracker](examples/review-tracker.csv) as CSV. Verify column counts, unique attempt IDs, earlier retest references, outcomes, and due dates. Use `unknown` for an incorrect answer when the cause is unclear.
- Review the staged diff for sensitive content and run `git diff --cached --check`. Preserve the [MIT License](LICENSE).

In the pull request, summarize the change, list checks performed, and flag unresolved design decisions.
