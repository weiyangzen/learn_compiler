# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzicboz-invalid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzicboz-invalid.s`
Purpose: negative tests for `+zicboz`. Important symbols/config: requires exactly one memory operand with zero offset for `cbo.zero`, and rejects `cbo.clean/flush/inval` without `Zicbom`. Dependencies/integration: parser and feature-gating regression; risk/study note: mirrors zicbom negative structure.
