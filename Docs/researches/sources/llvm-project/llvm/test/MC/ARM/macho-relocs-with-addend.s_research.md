# Research: sources/llvm-project/llvm/test/MC/ARM/macho-relocs-with-addend.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/macho-relocs-with-addend.s`
Purpose: positive coverage that Thumb and ARM branch relocations with addends still get the right Mach-O relocation type, even when they become scattered/internal. Important symbols are `_with_thumb`, `_with_arm`, `_dest`, and relocations `ARM_THUMB_RELOC_BR22` / `ARM_RELOC_BR24`. Integration role is Mach-O branch relocation typing with addended symbol references.
