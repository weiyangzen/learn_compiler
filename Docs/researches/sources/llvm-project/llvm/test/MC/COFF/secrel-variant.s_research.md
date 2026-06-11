# Research: sources/llvm-project/llvm/test/MC/COFF/secrel-variant.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/secrel-variant.s`
Purpose: checks `@SECREL32` relocations on AMD64, including addends applied in the instruction immediate. Important symbol is `values`; integration is COFF section-relative relocation emission, with risk around handling `values@SECREL32+8` as one relocation plus encoded addend.
