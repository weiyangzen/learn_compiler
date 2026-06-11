# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/fmul.s

Source group: `group-006939-3b571b0d8e4b`
Grouped report: `Docs/researches/groups/group-006939-3b571b0d8e4b_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/fmul.s`
Purpose: verifies FP multiply and widening multiply instructions (`vfmul`, `vfwmul`) across `.vv` and `.vf` forms. Important configuration: `+zve32f` is sufficient, confirming these ops live in the embedded FP vector subset rather than needing full `+v +f`. Integration role: covers the multiply slice of the FP arithmetic table and widening behavior. Risk/study note: this file is small but pairs with `fmacc.s`; together they cover both pure multiply and fused-multiply spaces.
