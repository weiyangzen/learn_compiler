# Research: sources/llvm-project/llvm/test/MC/ELF/relax-crash.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/relax-crash.s`
No-crash regression involving `.debug_line`, section switching, and `.loc` creating a `MCDwarfLineAddrFragment`. The purpose is robustness, not a particular encoded output.
