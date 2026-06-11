# Research: sources/llvm-project/llvm/test/MC/ARM/elf-reloc-condcall.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/elf-reloc-condcall.s`
Purpose: checks relocation kind selection for conditional/unconditional calls and branches. Important symbols are `bleq`, `bl`, `blx`, `beq`, and `b` targeting `some_label`; integration is choosing `R_ARM_CALL` versus `R_ARM_JUMP24`; risk is no Thumb coverage in this file.
