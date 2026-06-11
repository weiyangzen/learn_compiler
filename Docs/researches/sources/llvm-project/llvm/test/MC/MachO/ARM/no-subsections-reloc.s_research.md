# Research: sources/llvm-project/llvm/test/MC/MachO/ARM/no-subsections-reloc.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/ARM/no-subsections-reloc.s`
Purpose: proves that without `.subsections_via_symbols`, same-section non-local references can be resolved immediately with no relocations. `_foo` loads from `bar` in the same section, and the check requires `RelocationCount: 0`. Study note: atomization mode directly affects relocation emission on Mach-O.
