# Research: sources/llvm-project/llvm/test/MC/ARM/elf-reloc-02.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/elf-reloc-02.s`
Purpose: similar regression for local string label `.L.str` referenced by `movw/movt`, ensuring explicit symbol relocations rather than section+offset style. Integration is GNU-compat relocation emission for local rodata labels; risk is narrow.
