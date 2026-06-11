# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzfh-valid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzfh-valid.s`
Purpose: full encoding/disassembly regression for `+zfh`. Important symbols/config: half loads/stores with boundary immediates and `%lo` forms, fused/basic half arithmetic, sign/min/max, comparisons/classify, integer<->half moves/conversions, and rounding-mode variants. Dependencies/integration: core MC encoding coverage for Zfh across RV32/RV64; risk/study note: this is the main positive conformance test for half-precision scalar ops.
