# Research: sources/llvm-project/llvm/test/MC/MachO/reloc-diff.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/reloc-diff.s`
Purpose: tests 32-bit Mach-O `SECTDIFF` vs `LOCAL_SECTDIFF` selection for differences between local, external, and temporary labels in the same section. The six `.long` expressions force both external-aware and purely local difference relocations plus `PAIR` records. Study note: this documents how symbol visibility changes relocation flavor.
