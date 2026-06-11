# Research: sources/llvm-project/llvm/utils/lit/tests/diff-test-update-retry-failed-or-flaky.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/diff-test-update-retry-failed-or-flaky.py`
Same core scenario as above, but runs with `--test-output=failed-or-flaky` and additionally checks failure blocks include `Exit Code: 0` for fixed tests and verbose failure headers for unresolved ones. Purpose is printer-policy coverage for update/retry runs. No independent runtime logic.
