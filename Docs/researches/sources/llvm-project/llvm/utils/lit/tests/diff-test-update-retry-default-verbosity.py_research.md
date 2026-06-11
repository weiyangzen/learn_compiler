# Research: sources/llvm-project/llvm/utils/lit/tests/diff-test-update-retry-default-verbosity.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/diff-test-update-retry-default-verbosity.py`
Scenario test for `--update-tests` with retrying split-file updates under default verbosity. It copies fixture inputs to a temp directory, runs lit, diffs updated files against expected outputs, and checks attempt-by-attempt update logs. Integration role is verifying that retries can progressively repair multiple expected slices and that final summaries distinguish fixed vs failed tests. Risk/study note: correctness depends on exact output wording and retry counts.
