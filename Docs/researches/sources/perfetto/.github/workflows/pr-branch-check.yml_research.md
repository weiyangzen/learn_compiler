# Research: sources/perfetto/.github/workflows/pr-branch-check.yml

Source group: `group-007456-2716cd3f66c2`
Grouped report: `Docs/researches/groups/group-007456-2716cd3f66c2_research.md`

## `sources/perfetto/.github/workflows/pr-branch-check.yml`
- Purpose: guardrail preventing PRs from targeting `dev/*` branches, which would accidentally stack merges.
- Key symbols/deps: runs on PRs to `dev/**/*`; single bash step emits an explanatory failure and exits nonzero.
- Integration/risk/study: intentionally simple policy workflow; it complements human stacked-PR practices rather than code/build validation.
