# Research: sources/llvm-project/llvm/test/MC/ELF/common-error3.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/common-error3.s`
Checks redeclaration of a common symbol with different size is rejected instead of crashing. It is a robustness regression for symbol redefinition diagnostics.
