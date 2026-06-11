# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzicbom-invalid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzicbom-invalid.s`
Purpose: negative tests for cache-block management extension `+zicbom`. Important symbols/config: missing operands, bad operand formatting, enforced zero-only offsets for `cbo.clean/flush/inval`, and rejection of `cbo.zero` without `Zicboz`. Dependencies/integration: stresses MC operand parser and feature gating; risk/study note: good shape validation, no relocation behavior.
