# Research: sources/llvm-project/llvm/test/MC/LoongArch/lsx/stelm.s

Source group: `group-006917-cca969e988af`
Grouped report: `Docs/researches/groups/group-006917-cca969e988af_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/stelm.s`
Validates element stores `vstelm.{b,h,w,d}` with scaled offsets and lane indices. Study note: the lane-index immediate class and the scaled address immediate class are both visible here and diagnosed in `invalid-imm.s`.
