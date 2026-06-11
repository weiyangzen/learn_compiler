# Research: sources/llvm-project/llvm/test/MC/ARM/macho-movwt.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/macho-movwt.s`
Purpose: verifies Mach-O relocation emission for `movw`/`movt` lower/upper 16-bit symbol references with addends in Thumb and ARM. Important symbols are `_x`, paired `movw`/`movt` instructions with `+4` and `+0x1000`, and the expected `ARM_RELOC_HALF` / `ARM_RELOC_PAIR` entries. Integration role is Mach-O relocation encoding for split immediates; risk is high because Mach-O half relocations are non-intuitive and partner ordering matters.
