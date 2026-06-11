# Research: sources/llvm-project/llvm/test/MC/AArch64/macho-addend-range.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/macho-addend-range.s`
Purpose: Mach-O range check for `@PAGE` addends on `adrp`. It establishes that `±0x7fffff` is accepted but `+0x800000` / `-0x800001` is rejected; integration is Mach-O relocation addend validation, with risk of off-by-one bounds.
