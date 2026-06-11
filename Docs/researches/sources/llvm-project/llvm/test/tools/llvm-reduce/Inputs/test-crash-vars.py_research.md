# Research: sources/llvm-project/llvm/test/tools/llvm-reduce/Inputs/test-crash-vars.py

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-reduce/Inputs/test-crash-vars.py`
Purpose: Verifies environment-variable sanitization/preservation for crash reporting and symbolization.

Important symbols/configuration: Reads `LLVM_DISABLE_CRASH_REPORT` and `LLVM_DISABLE_SYMBOLIZATION`; exits nonzero unless both equal string `"1"`.

Dependencies: Python `os`, `sys`; depends entirely on process environment.

Integration role: Harness check for `llvm-reduce` when invoking crashing/diagnostic subprocesses.

Risks: Exact-string comparison means `"true"`/`"0"`/unset behave differently; that is likely intentional.

Study notes: The comment explains the semantic edge case: explicit `"0"` should survive when environment preservation is expected.
