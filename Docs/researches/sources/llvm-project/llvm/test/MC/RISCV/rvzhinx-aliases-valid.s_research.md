# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzhinx-aliases-valid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzhinx-aliases-valid.s`
Purpose: alias coverage for `+zhinx` half-precision operations in integer registers. Important symbols/config: `fmv/fabs/fneg`, `fgt/fge` canonicalization, and omitted-rounding aliases for fused/basic arithmetic, sqrt, and integer conversions. Dependencies/integration: mirrors `zfh` alias behavior but routed through integer-register operand classes; risk/study note: no load/store aliases because HINX variants avoid FP register memory ops.
