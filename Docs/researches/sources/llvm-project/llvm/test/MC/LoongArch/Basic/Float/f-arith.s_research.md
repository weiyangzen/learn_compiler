# Research: sources/llvm-project/llvm/test/MC/LoongArch/Basic/Float/f-arith.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Float/f-arith.s`
Base single-precision FP arithmetic encoding suite for LoongArch. Important coverage mirrors the D file but for `.s` ops: arithmetic, fused multiply-add, min/max, abs/neg/sqrt, reciprocal approximations, scale, copy-sign, and classify; it integrates as baseline FP opcode coverage. Risk is low and the structure is regular.
