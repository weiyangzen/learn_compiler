# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/per-test-coverage-by-lit-cfg/per-test-coverage-by-lit-cfg.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/per-test-coverage-by-lit-cfg/per-test-coverage-by-lit-cfg.py`
Simple script that prints `LLVM_PROFILE_FILE` from the environment. Its two `RUN:` lines plus the config preamble let lit verify that each command gets a unique `.profraw` suffix. Integration role is environment injection coverage, not application logic.
