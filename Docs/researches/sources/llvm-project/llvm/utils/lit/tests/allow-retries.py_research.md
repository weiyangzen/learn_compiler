# Research: sources/llvm-project/llvm/utils/lit/tests/allow-retries.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/allow-retries.py`
Driver test for retry behavior. It uses `%{lit}` and multiple fixture suites to verify `ALLOW_RETRIES`, `config.test_retry_attempts`, `--max-retries-per-test`, and per-test coverage interaction, checking exact status labels like `FLAKYPASS` and attempt counters with `FileCheck`. Integration role is high-level policy precedence coverage. Study note: it also guards against retry-related script reprocessing bugs such as duplicated `%dbg(...)` or accumulated coverage exports.
