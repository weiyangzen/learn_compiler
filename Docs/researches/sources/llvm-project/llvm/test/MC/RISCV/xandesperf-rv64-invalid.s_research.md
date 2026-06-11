# Research: sources/llvm-project/llvm/test/MC/RISCV/xandesperf-rv64-invalid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xandesperf-rv64-invalid.s`
Purpose: RV64-specific negative coverage for `+xandesperf`. Important symbols/config: widened bit-index limits, `lwugp` aligned-range checks, and 8-byte aligned `ldgp/sdgp` offset constraints. Dependencies/integration: ensures operand validators are XLEN-sensitive; risk/study note: important because RV32 and RV64 immediate classes differ.
