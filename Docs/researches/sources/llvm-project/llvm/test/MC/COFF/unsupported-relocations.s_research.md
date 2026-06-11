# Research: sources/llvm-project/llvm/test/MC/COFF/unsupported-relocations.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/unsupported-relocations.s`
Purpose: negative test for relocation kinds unsupported on COFF, here `_GLOBAL_OFFSET_TABLE_`. Integration is target-specific relocation filtering; risk is silently accepting ELF-only relocation expressions on COFF.
