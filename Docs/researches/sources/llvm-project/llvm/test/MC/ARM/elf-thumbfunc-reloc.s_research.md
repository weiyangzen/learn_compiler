# Research: sources/llvm-project/llvm/test/MC/ARM/elf-thumbfunc-reloc.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/elf-thumbfunc-reloc.s`
Purpose: verifies that data relocation against a Thumb function uses symbol `f`, preserving the Thumb-bit semantics in symbol value handling. Important symbols are Thumb function `f` and data pointer `ptr`; integration is Thumb-function symbol typing plus `R_ARM_ABS32` relocation target selection; risk is indirect verification of bit 0.
