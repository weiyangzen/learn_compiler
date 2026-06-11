# Research: sources/llvm-project/llvm/test/MC/ELF/prefalign.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/prefalign.s`
Main behavioral test for `.prefalign`: interaction with section `sh_addralign`, multiple directives on one end symbol, NOP vs byte fill, multiple functions per section, body-size clamping, and BSS zero-fill legality. This is the definitive study file for the directive.
