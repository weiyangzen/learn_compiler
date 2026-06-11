# Research: sources/llvm-project/llvm/test/MC/ARM/elf-reloc-01.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/elf-reloc-01.s`
Purpose: regression test that a local symbol `_MergedGlobals` referenced by `movw` gets an explicit symbol relocation, matching ARM/GCC expectations. Integration is ELF relocation symbol-choice policy for local data symbols; risk is one relocation form only.
