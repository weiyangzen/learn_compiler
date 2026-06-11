# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/rv32-immediate.s

Source group: `group-006939-3b571b0d8e4b`
Grouped report: `Docs/researches/groups/group-006939-3b571b0d8e4b_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/rv32-immediate.s`
Purpose: special-case parser test for RV32 immediate acceptance, showing 32-bit constants that sign-extend to valid `simm5` RVV immediates are accepted. Important examples are `0xfffffff0` printing as `-16` and `0xfffffff1` participating in alias lowering to `vmsleu.vi ... -16`. Integration role: validates assembler immediate parsing behavior on RV32 specifically, not general opcode encoding. Study note: this file is about frontend constant folding/sign interpretation rather than ISA feature gating.
