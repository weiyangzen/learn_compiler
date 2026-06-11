# Research: sources/llvm-project/llvm/test/MC/COFF/relocation-imgrel.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/relocation-imgrel.s`
Purpose: tests `@imgrel`/`.rva` lowering to image-relative relocations on 32-bit and 64-bit COFF. Important symbols are `foo`, `.Llabel`, `.Lother`, and emitted `DIR32NB/ADDR32NB` relocations; integration is PE/COFF image-base-relative addressing, with risk around architecture-specific relocation choice and addend encoding in raw data.
