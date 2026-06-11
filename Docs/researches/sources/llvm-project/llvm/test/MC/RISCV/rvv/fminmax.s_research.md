# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/fminmax.s

Source group: `group-006939-3b571b0d8e4b`
Grouped report: `Docs/researches/groups/group-006939-3b571b0d8e4b_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/fminmax.s`
Purpose: tests floating min/max operations in vector/vector and vector/scalar-FP forms. Dependencies and role match the standard FP MC pattern: positive encode/disassemble checks under `+zve32f`, negative gating otherwise. Study note: this file complements integer `minmax.s`; comparing the encodings highlights consistent operand-mode handling across integer and FP ALU families.
