# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzimop-valid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzimop-valid.s`
Purpose: positive tests for `+zimop` MOP instructions. Important symbols/config: covers `mop.r.0`, `mop.r.31`, `mop.rr.0`, and `mop.rr.7` encodings/disassembly. Dependencies/integration: minimal MC coverage for the instruction family on RV32/RV64; risk/study note: only a few boundary opcodes are sampled.
