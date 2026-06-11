# Research: sources/llvm-project/llvm/test/MC/CSKY/lrw-stretch.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/CSKY/lrw-stretch.s`
Purpose: regression that relaxation-induced code growth upstream of a constant pool does not spuriously force nearby `lrw16` into misaligned `lrw32`. Important structure is two `br16 external` sites, two `lrw16`s, repeated `addu16`, and `.p2align 2`; integration is fused relaxation+layout, with risk around cumulative stretch accounting.
