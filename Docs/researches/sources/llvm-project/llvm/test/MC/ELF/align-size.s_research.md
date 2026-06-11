# Research: sources/llvm-project/llvm/test/MC/ELF/align-size.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/align-size.s`
Confirms alignment padding contributes to section size: `.zero 4` then `.align 8` must leave `.text` at size 8. It is a minimal layout test for fragment sizing; if alignment accounting changes, this file catches silent section-size regressions.
