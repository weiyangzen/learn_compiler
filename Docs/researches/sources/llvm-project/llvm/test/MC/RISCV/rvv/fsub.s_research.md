# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/fsub.s

Source group: `group-006939-3b571b0d8e4b`
Grouped report: `Docs/researches/groups/group-006939-3b571b0d8e4b_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/fsub.s`
Purpose: checks floating subtraction, reverse subtraction, and widening subtraction families: `vfsub`, `vfrsub`, `vfwsub`, and `vfwsub.w*`. Dependencies and integration role mirror `fadd.s` but for subtract semantics and their widening source variants. Study note: `vfrsub.vf` again proves that reversed scalar/vector order is encoded distinctly, not merely printed differently.
