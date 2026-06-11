# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.9a-cssc.s

Source group: `group-006747-ca5413b80601`
Grouped report: `Docs/researches/groups/group-006747-ca5413b80601_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.9a-cssc.s`
Positive and missing-feature coverage for FEAT_CSSC scalar instructions and immediate aliases: `abs`, `cnt`, `ctz`, `smax/smin/umax/umin` in register and immediate forms. It validates both 32-bit and 64-bit encodings, including edge immediates like `#255` and `#-1`, under `+v8.9a`/`+v9.4a`. Study note: this file is valuable because several mnemonics overlap conceptually with existing operations but encode differently.
