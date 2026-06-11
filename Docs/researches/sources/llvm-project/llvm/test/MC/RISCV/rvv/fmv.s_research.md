# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/fmv.s

Source group: `group-006939-3b571b0d8e4b`
Grouped report: `Docs/researches/groups/group-006939-3b571b0d8e4b_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/fmv.s`
Purpose: validates scalar/vector FP move instructions `vfmv.v.f`, `vfmv.f.s`, and `vfmv.s.f`. Important symbols are the differing operand classes: full-vector splat from FP scalar, scalar extract from element 0, and scalar insert into element 0. Integration role: checks that MC layer distinguishes data movement from arithmetic/sign-injection aliases. Study note: these are ABI-relevant because they bridge vector registers and scalar FP calling-convention registers like `fa0`.
