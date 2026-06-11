# Research: sources/llvm-project/llvm/test/MC/COFF/secrel32.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/secrel32.s`
Purpose: minimal check that `.secrel32 Lfoo` in `.text` becomes `IMAGE_REL_I386_SECREL .text`. Integration is basic section-relative relocation lowering.
