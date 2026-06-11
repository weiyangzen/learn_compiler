# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/load.s

Source group: `group-006939-3b571b0d8e4b`
Grouped report: `Docs/researches/groups/group-006939-3b571b0d8e4b_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/load.s`
Purpose: positive coverage for RVV loads: mask loads, unit-stride, fault-only-first, strided, indexed unordered/ordered, and whole-register loads across EEW/segment counts. Important configuration uses `--M no-aliases`, plus both `(a0)` and `0(a0)` spellings to verify canonical printing of zero-offset memory operands. Integration role: validates the full addressing-mode matrix and feature gating for 64-bit element loads versus `Zve32x`/`Zve64x`. Study note: the file is a useful map of how load opcode subfamilies differ only in a few encoding bits.
