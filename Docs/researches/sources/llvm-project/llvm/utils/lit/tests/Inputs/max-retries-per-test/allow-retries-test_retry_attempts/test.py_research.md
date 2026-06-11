# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/max-retries-per-test/allow-retries-test_retry_attempts/test.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/max-retries-per-test/allow-retries-test_retry_attempts/test.py`
Same counter-based flaky script shape, but with `# ALLOW_RETRIES: 10`. Integration role is checking that a larger per-file allowance can override a smaller config-wide retry setting. Risk/study note: persistent counter semantics are the same as the other retry fixtures.
