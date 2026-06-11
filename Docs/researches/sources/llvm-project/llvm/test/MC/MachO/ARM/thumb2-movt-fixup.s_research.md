# Research: sources/llvm-project/llvm/test/MC/MachO/ARM/thumb2-movt-fixup.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/ARM/thumb2-movt-fixup.s`
Purpose: checks `ARM_RELOC_HALF_SECTDIFF` plus `ARM_RELOC_PAIR` emission for `movt` of a section-difference expression `_wilma-(LPC0_0+4)`. Important symbols are `_fred`, `_wilma`, and local `LPC0_0`. Study note: this covers a nontrivial relocation form where halfword fixups encode a sectdiff rather than a plain symbol address.
