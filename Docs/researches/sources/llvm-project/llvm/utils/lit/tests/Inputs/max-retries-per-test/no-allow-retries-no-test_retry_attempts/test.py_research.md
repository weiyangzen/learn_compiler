# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/max-retries-per-test/no-allow-retries-no-test_retry_attempts/test.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/max-retries-per-test/no-allow-retries-no-test_retry_attempts/test.py`
Counter-driven flaky script without retry metadata in the file. It succeeds on the fourth invocation and otherwise fails after incrementing the counter file. Integration role is checking that CLI retry policy alone can rescue a flaky test.
