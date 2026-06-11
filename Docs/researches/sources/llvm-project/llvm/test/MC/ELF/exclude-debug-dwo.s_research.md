# Research: sources/llvm-project/llvm/test/MC/ELF/exclude-debug-dwo.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/exclude-debug-dwo.s`
Confirms `.debug_*.dwo` sections get `SHF_EXCLUDE`, with `.debug_str.dwo` also keeping merge/string flags. It validates default section-flag policy for split-DWARF payload sections.
