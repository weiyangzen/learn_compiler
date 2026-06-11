# Research: sources/llvm-project/llvm/test/MC/COFF/seh-section-2.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/seh-section-2.s`
Purpose: checks multiple SEH procedures in COMDAT/associative text sections produce distinct `.text`, `.xdata`, and `.pdata` sections with correct associative aux defs. Important symbols are `f` and local `g`, both tied to `f`’s COMDAT family; integration is section splitting across multiple handlers/procs, with risk around duplicate associations or checksum/length mix-ups.
