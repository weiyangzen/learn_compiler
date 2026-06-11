# Research: sources/llvm-project/llvm/test/MC/ELF/common-error1.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/common-error1.s`
Negative test: a common symbol defined by `.comm` cannot be used in a `.set` assignment expression afterward. This protects symbol-kind invariants for common symbols.
