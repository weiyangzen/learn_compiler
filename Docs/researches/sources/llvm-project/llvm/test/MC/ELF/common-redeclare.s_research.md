# Research: sources/llvm-project/llvm/test/MC/ELF/common-redeclare.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/common-redeclare.s`
Positive case for identical repeated `.comm C,4,4`, which must be accepted and keep the symbol as `OBJECT GLOBAL DEFAULT COM`. It defines the idempotent redeclare behavior.
