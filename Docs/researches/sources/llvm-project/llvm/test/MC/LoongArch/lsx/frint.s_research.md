# Research: sources/llvm-project/llvm/test/MC/LoongArch/lsx/frint.s

Source group: `group-006917-cca969e988af`
Grouped report: `Docs/researches/groups/group-006917-cca969e988af_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/frint.s`
Covers FP rounding instructions across multiple rounding modes: nearest-even, toward-zero, plus/minus infinity, and default `vfrint`, for `.s` and `.d`. This is a good study file for how LSX encodes many mode variants as nearby unary opcodes rather than immediates.
