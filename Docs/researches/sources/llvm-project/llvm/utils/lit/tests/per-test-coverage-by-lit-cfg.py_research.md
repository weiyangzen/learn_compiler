# Research: sources/llvm-project/llvm/utils/lit/tests/per-test-coverage-by-lit-cfg.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/per-test-coverage-by-lit-cfg.py`
High-level test for config-driven per-test coverage. It runs both internal and external shell variants with `-a`, checks the command output stream name, and verifies unique `LLVM_PROFILE_FILE` exports for preamble plus each `RUN:` line. Integration role is coverage instrumentation injection.
