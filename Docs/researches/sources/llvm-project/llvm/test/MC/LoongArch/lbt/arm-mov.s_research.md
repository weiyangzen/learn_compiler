# Research: sources/llvm-project/llvm/test/MC/LoongArch/lbt/arm-mov.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lbt/arm-mov.s`
Purpose: checks ARM-translation move/flag helper instructions `armmove`, `armmov.{w,d}`, `armmfflag`, and `armmtflag`. Role: protects opcode mapping for LBT ARM state-manipulation operations. Study note: register/flag helpers are separated cleanly from ALU and shift helper files.
