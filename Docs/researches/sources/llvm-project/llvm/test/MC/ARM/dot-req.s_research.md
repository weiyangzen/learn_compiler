# Research: sources/llvm-project/llvm/test/MC/ARM/dot-req.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/dot-req.s`
Purpose: validates `.req` alias redefinition rules and usage in instructions. Important symbols are `fred .req r5`, repeat definition to same register, `.unreq fred`, then rebind to `r6`; integration is assembler symbol alias lifecycle; risk is no negative redefinition case.
