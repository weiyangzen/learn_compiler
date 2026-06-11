# Research: sources/llvm-project/llvm/test/MC/RISCV/xandesvbfhcvt-valid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xandesvbfhcvt-valid.s`
Purpose: positive-and-gated coverage for Andes vector BF16 conversion extension. Important symbols/config: `nds.vfwcvt.s.bf16` and `nds.vfncvt.bf16.s`, with failure when `+xandesvbfhcvt` is absent. Dependencies/integration: tests vendor vector mnemonic registration on RV32/RV64; risk/study note: minimal instruction surface.
