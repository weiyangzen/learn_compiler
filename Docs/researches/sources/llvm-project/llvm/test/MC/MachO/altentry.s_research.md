# Research: sources/llvm-project/llvm/test/MC/MachO/altentry.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/altentry.s`
Purpose: tests `.alt_entry` handling and alternate-entry flags for symbols at exact offsets into data/text atoms. `_baz`, `_offsetsym1`, `_offsetsym2`, and `_offsetsym3` must get `0x200` flags, while `_foo`, `_bar`, and `_offsetsym0` do not. Integration role: Mach-O-specific symbol metadata test important for linker/dead-strip semantics.
