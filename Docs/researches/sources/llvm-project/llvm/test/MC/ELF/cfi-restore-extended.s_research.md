# Research: sources/llvm-project/llvm/test/MC/ELF/cfi-restore-extended.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/cfi-restore-extended.s`
Checks that `.cfi_restore` supports register numbers above 63 by emitting `DW_CFA_restore_extended` for register 89 while still using the compact form for `%rbp`. It specifically guards the threshold between compact and extended encodings.
