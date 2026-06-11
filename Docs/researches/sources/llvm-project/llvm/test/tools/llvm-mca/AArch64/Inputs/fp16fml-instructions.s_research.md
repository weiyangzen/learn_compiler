# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Inputs/fp16fml-instructions.s

Source group: `group-007032-d82ae04ebd5e`
Grouped report: `Docs/researches/groups/group-007032-d82ae04ebd5e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Inputs/fp16fml-instructions.s`
This file enumerates FP16 FML long multiply-add/subtract instructions and their upper-half forms: `fmlal`, `fmlal2`, `fmlsl`, `fmlsl2`, each in scalar-lane and full-vector variants. It specifically stresses element selection syntax like `v0.h[1]` and `v0.h[3]`, which is often where assembler bugs surface. Integration role is targeted extension coverage; risk is limited operand diversity outside the chosen lane/vector patterns.
