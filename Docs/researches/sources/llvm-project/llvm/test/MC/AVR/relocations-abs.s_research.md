# Research: sources/llvm-project/llvm/test/MC/AVR/relocations-abs.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/relocations-abs.s`
Tiny object test ensuring `.short 1f` against a local text label yields `R_AVR_16 .text+0x2`. It focuses on section-relative absolute relocations rather than instruction fixups.
