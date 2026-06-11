# Research: sources/llvm-project/llvm/test/MC/MachO/ARM/static-movt-relocs.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/ARM/static-movt-relocs.s`
Purpose: validates relocation pairs for `movw`/`movt` with static symbol-plus-constant expressions in Thumb. `bar + 16` should produce `ARM_RELOC_HALF` plus `ARM_RELOC_PAIR` entries with the expected lengths and symbol references. Integration role: halfword relocation bookkeeping is ABI-sensitive and easy to misorder.
