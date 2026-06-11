# Research: sources/llvm-project/llvm/test/MC/ELF/many-sections-3.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/many-sections-3.s`
Another large-section-count test, this time ensuring a high section index that numerically resembles `SHN_COMMON` is still interpreted as an ordinary section. It cross-checks both `llvm-readobj` and `llvm-nm`.
