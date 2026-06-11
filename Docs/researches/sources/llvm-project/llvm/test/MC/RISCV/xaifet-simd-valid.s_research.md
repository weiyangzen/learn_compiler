# Research: sources/llvm-project/llvm/test/MC/RISCV/xaifet-simd-valid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xaifet-simd-valid.s`
Purpose: broad positive-and-gated coverage for `+xaifet` SIMD/scalar/vector-like arithmetic and masking ops on RV64. Important symbols/config: many `aif.*` FP/INT ops, conversions, memory forms, rounding modes, mask ops (`aif.maskand`, `aif.mov.m.x`), and failure when `XAIFET` is missing or on RV32. Dependencies/integration: stresses vendor instruction table completeness and disassembler mnemonics; risk/study note: coverage is breadth-first, so semantic corner cases are outside scope.
