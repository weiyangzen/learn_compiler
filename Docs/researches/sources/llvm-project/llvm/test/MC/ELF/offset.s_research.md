# Research: sources/llvm-project/llvm/test/MC/ELF/offset.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/offset.s`
Tests symbol assignment to offsets within another symbol’s section, including value, section, and `st_size` inheritance across aliases and `.symver`. It is one of the best files here for understanding how LLVM propagates symbol metadata through `.set`/equates.
