# Research: sources/llvm-project/llvm/test/MC/ELF/bad-expr2.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/bad-expr2.s`
Checks that `call foo - bar` across different sections cannot be represented and must error. This is a focused regression for cross-section difference handling in instruction operands.
