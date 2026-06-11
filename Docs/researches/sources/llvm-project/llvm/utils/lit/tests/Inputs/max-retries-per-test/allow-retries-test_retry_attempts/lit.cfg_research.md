# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/max-retries-per-test/allow-retries-test_retry_attempts/lit.cfg

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/max-retries-per-test/allow-retries-test_retry_attempts/lit.cfg`
Same base setup as the previous suite, but with `config.test_retry_attempts = 2`. Its purpose is to test interaction between file-local `ALLOW_RETRIES` and config-wide retry attempts. Study note: the intended precedence must be read from higher-level tests, not this file alone.
