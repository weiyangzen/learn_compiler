# Research: sources/llvm-project/llvm/test/MC/MachO/ARM/darwin-Thumb-reloc.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/ARM/darwin-Thumb-reloc.s`
Purpose: equivalent broad object-layout test for Thumb Darwin. It checks `ARM_THUMB_RELOC_BR22` for `blx _printf` and an `ARM_RELOC_SECTDIFF` pair for a literal to `L_.str-(LPC0_0+4)`, plus `ThumbDef` symbol flags on `_main`. Risk: Thumb/ARM mode bookkeeping and relocation offsets are common regression points.
