# Research: sources/llvm-project/llvm/test/MC/ARM/seh-checks.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/seh-checks.s`
Negative Windows ARM SEH validation for mismatched prologue/epilogue directive lengths. `func2` and `func3` intentionally mismatch actual instruction byte counts vs `.seh_*` descriptions, while `func1` is exempt because alignment makes epilogue length indeterminate. This file integrates instruction-size accounting with unwind directive validation.
