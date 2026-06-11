# Research: sources/llvm-project/llvm/test/MC/ELF/org.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/org.s`
Validates `.org` growth in both `.text` and `.bss`, including that `.org` in a `SHT_NOBITS` section is treated as zero initialization. It is a direct layout test for absolute location advancement.
