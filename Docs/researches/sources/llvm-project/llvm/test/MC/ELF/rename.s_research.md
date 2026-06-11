# Research: sources/llvm-project/llvm/test/MC/ELF/rename.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/rename.s`
Regression for `.symver` renaming: relocation-canonicalization decisions must be made on the original symbol, then renamed only if symbol-based relocation is selected. It protects against using versioned names too early in relocation analysis.
