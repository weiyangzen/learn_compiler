# Research: sources/llvm-project/llvm/test/MC/MachO/i386-large-relocations.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/i386-large-relocations.s`
Purpose: regression for very large i386 Mach-O relocation addends that cannot fit the 24-bit scattered-relocation format. References like `_bar+8`, `_bar+24`, and `_bar+16` in a huge `__DATA,__const` section must fall back to non-scattered `GENERIC_RELOC_VANILLA` against `__bss`. Study note: this is a format-limit fallback test.
