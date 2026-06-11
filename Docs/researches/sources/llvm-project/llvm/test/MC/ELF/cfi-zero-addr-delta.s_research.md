# Research: sources/llvm-project/llvm/test/MC/ELF/cfi-zero-addr-delta.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/cfi-zero-addr-delta.s`
Ensures no `DW_CFA_advance_loc 0` is emitted when remember/restore state occurs without PC movement. This guards a subtle encoder bug around redundant location advances.
