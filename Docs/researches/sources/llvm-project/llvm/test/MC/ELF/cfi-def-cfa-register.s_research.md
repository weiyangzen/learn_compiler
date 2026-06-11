# Research: sources/llvm-project/llvm/test/MC/ELF/cfi-def-cfa-register.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/cfi-def-cfa-register.s`
Tests register-number normalization for `.cfi_def_cfa_register 6`, which pretty-prints as `%rbp` and encodes `DW_CFA_def_cfa_register`. It couples parser register aliases with DWARF register mapping.
