# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Inputs/complxnum-instructions.s

Source group: `group-007032-d82ae04ebd5e`
Grouped report: `Docs/researches/groups/group-007032-d82ae04ebd5e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Inputs/complxnum-instructions.s`
This is a tiny corpus for complex-number SIMD instructions, specifically `fcadd` and `fcmla` in 2-lane and 4-lane single-precision forms with rotation immediates. Its main dependency is support for the AArch64 complex arithmetic extension and the relevant immediate encodings (`0`, `90`, `270`). Integration role is lightweight parse/feature coverage; risk is that only a few legal rotations and operand shapes are represented.
