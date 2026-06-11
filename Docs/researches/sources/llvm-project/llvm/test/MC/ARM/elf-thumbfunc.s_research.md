# Research: sources/llvm-project/llvm/test/MC/ARM/elf-thumbfunc.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/elf-thumbfunc.s`
Purpose: validates Thumb-function symbol values for a defined function and aliases. Important symbols are `foo`, `bar = foo`, and `baz = foo + 2`, expecting values `0x1`, `0x1`, and `0x3`; integration is Thumb-bit propagation through symbol aliases; risk is no relocation coverage.
