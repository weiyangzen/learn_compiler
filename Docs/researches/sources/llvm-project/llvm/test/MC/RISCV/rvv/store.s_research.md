# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/store.s

Source group: `group-006939-3b571b0d8e4b`
Grouped report: `Docs/researches/groups/group-006939-3b571b0d8e4b_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/store.s`
Purpose: positive coverage for RVV stores: mask store, unit-stride, strided, indexed unordered/ordered, and whole-register stores. Important configuration mirrors `load.s` with `--M no-aliases` and zero-offset canonicalization checks from `0(a0)` to `(a0)`. Integration role: validates the full store addressing matrix and gating of 64-bit EEW store forms behind `Zve64x`/`V`. Study note: reading `load.s` and `store.s` together gives a nearly complete visible map of RVV memory op encodings.
