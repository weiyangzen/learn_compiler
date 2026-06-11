# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/max-retries-per-test/allow-retries-no-test_retry_attempts/lit.cfg

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/max-retries-per-test/allow-retries-no-test_retry_attempts/lit.cfg`
Configures a `.py` `ShTest` suite and injects `%python` and `%counter` substitutions from lit params. It intentionally does not set `config.test_retry_attempts`, leaving per-file `ALLOW_RETRIES` and CLI max-retries to drive behavior. Integration role is precedence testing for retry limits.
