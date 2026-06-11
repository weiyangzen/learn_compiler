# Research: sources/llvm-project/llvm/test/MC/ELF/cfi-advance-loc2.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/cfi-advance-loc2.s`
Forces a large PC advance (`.zero 255`) so the frame encoder must choose `cfi_advance_loc2`-style encoding. It is a good micro-test for DWARF CFA opcode size selection.
