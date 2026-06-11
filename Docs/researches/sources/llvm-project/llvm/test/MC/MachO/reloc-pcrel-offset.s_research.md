# Research: sources/llvm-project/llvm/test/MC/MachO/reloc-pcrel-offset.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/reloc-pcrel-offset.s`
Purpose: ensures PC-relative relocations use the correct stored offset on i386 Mach-O when calling a same-section symbol under `.subsections_via_symbols`. `_a`/`_b` share an address, and `call _a` yields a relocation at offset `0x1` against `__text`. Integration role: relocation-offset field correctness.
