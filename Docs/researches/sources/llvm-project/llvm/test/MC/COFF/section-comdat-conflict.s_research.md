# Research: sources/llvm-project/llvm/test/MC/COFF/section-comdat-conflict.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/section-comdat-conflict.s`
Purpose: negative test for symbol/COMDAT conflicts when a section names an already-defined symbol as its leader. Important symbols are `bar` and `foo` with `.section .abcd,"xr",discard,bar`; integration is COMDAT leader uniqueness enforcement.
