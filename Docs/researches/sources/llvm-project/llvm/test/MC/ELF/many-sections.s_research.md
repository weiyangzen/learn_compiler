# Research: sources/llvm-project/llvm/test/MC/ELF/many-sections.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/many-sections.s`
Near-threshold counterpart to `many-sections-2.s`: one section short of requiring `.symtab_shndx`, so none should be created. It documents the exact transition point at `SHN_LORESERVE`.
