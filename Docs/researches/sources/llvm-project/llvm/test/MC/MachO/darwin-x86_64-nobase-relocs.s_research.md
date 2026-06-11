# Research: sources/llvm-project/llvm/test/MC/MachO/darwin-x86_64-nobase-relocs.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/darwin-x86_64-nobase-relocs.s`
Purpose: regression proving that a same-section jump to a temporary label can be fully resolved without relocations when there is no intervening non-temporary base symbol. `jmp Lbar` is encoded directly, and the object must have zero relocations. Study note: this depends on atom/base-symbol selection rules in Mach-O.
