# Research: sources/llvm-project/llvm/test/MC/ELF/many-sections-2.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/many-sections-2.s`
Creates enough sections to require `.symtab_shndx`, then checks extended section indices for symbols in section number `0xFF00`. This is important ELF metadata scalability coverage.
