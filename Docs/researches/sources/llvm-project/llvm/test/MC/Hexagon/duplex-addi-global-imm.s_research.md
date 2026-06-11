# Research: sources/llvm-project/llvm/test/MC/Hexagon/duplex-addi-global-imm.s

Source group: `group-006914-abe8b983eb1b`
Grouped report: `Docs/researches/groups/group-006914-abe8b983eb1b_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/duplex-addi-global-imm.s`
Purpose: ensures a packet with `add(r0,##g)` and `r1=#0` duplexes correctly despite a global relocation immediate. Risk is relocatable immediates blocking legal compounding.
