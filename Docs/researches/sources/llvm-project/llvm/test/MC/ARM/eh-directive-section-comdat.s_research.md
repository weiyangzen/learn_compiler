# Research: sources/llvm-project/llvm/test/MC/ARM/eh-directive-section-comdat.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/eh-directive-section-comdat.s`
Purpose: ensures EH sections for a COMDAT function are grouped into the same ELF section group with proper `SHF_GROUP` and `Link` fields. Important symbol is weak `func1` in `.TEST1,"axG",...,comdat`; integration is EHABI section generation plus ELF COMDAT grouping and relocation sections; risk is dependence on section indices.
