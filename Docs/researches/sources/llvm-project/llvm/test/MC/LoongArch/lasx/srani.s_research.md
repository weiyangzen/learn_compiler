# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/srani.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/srani.s`
Purpose: verifies immediate narrowing arithmetic-right-shift instructions `xvsrani.*`, including the wide `d.q` case. Role: protects immediate-control narrowing shift encodings. Study note: width-dependent immediate ranges are one of the main risks here.
