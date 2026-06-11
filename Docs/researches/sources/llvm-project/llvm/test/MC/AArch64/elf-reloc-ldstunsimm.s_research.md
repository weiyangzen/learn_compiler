# Research: sources/llvm-project/llvm/test/MC/AArch64/elf-reloc-ldstunsimm.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/elf-reloc-ldstunsimm.s`
Purpose: verifies size-specific `#:lo12:` relocations for unsigned-offset loads/stores. Key relocation kinds are `LDST8/16/32/64/128_ABS_LO12_NC`; integration is scale-aware load/store fixup selection, with risk around 128-bit FP/SIMD stores.
