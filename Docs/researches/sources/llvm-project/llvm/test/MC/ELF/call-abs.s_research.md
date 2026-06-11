# Research: sources/llvm-project/llvm/test/MC/ELF/call-abs.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/call-abs.s`
Checks that `calll 42` in i386 emits a relocation entry with symbol `-` and `R_386_PC32`. It captures how absolute call immediates are normalized into relocation form instead of being treated as fully resolved constants.
