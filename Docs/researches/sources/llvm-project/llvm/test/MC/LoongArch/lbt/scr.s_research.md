# Research: sources/llvm-project/llvm/test/MC/LoongArch/lbt/scr.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lbt/scr.s`
Purpose: verifies special SCR register transfer and jump instructions: `movgr2scr`, `movscr2gr`, `jiscr0`, and `jiscr1`. Role: protects special-register operand parsing and encoding for this small extension area. Study note: cross-register-class movement is the main theme here.
