# Research: sources/llvm-project/llvm/test/MC/CSKY/const-pool.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/CSKY/const-pool.s`
Purpose: tests constant-pool reach/selection and relocation kinds in CSKY `lrw` lowering. Important symbols are `.LCPI1_1/.LCPI1_2` and relocations `GOTOFF`, `GOT32`, `PLT32`, `TLS_*`; integration is literal-pool placement plus relocation emission, with risk around deciding between `lrw16` and `lrw32`.
