# Research: sources/llvm-project/llvm/test/MC/ELF/section-flags-unknown.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/section-flags-unknown.s`
Rejects processor-specific section flags on unrelated targets, while implicitly documenting that flags like `y` and `l` are target-specific. It is parser validation tied to target feature tables.
