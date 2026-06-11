# Research: sources/llvm-project/llvm/test/MC/LoongArch/lsx/extrins.s

Source group: `group-006917-cca969e988af`
Grouped report: `Docs/researches/groups/group-006917-cca969e988af_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/extrins.s`
Tests `vextrins.{b,h,w,d}` with 8-bit immediates, checking one sample per width. Study note: the file is especially useful for instruction formats where one immediate encodes sub-lane insert/extract control rather than a simple shift count.
