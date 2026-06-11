# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/frecip.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/frecip.s`
Purpose: checks reciprocal estimate and reciprocal instructions `xvfrecip.*` and `xvfrecipe.*`. Role: protects unary FP-vector estimate opcode families. Study note: the mnemonic distinction between exact/estimate is the main thing this file locks down.
