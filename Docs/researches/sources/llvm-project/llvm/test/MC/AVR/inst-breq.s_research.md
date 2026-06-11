# Research: sources/llvm-project/llvm/test/MC/AVR/inst-breq.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/inst-breq.s`
Purpose: tests `breq` aliasing to `brbs 1` plus PC-relative relocation/disassembly. Important coverage includes negative offsets and symbolic target `bar`. Study note: disassembly must prefer the condition mnemonic alias.
