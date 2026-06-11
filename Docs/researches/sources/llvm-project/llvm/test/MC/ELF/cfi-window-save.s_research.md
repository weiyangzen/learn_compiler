# Research: sources/llvm-project/llvm/test/MC/ELF/cfi-window-save.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/cfi-window-save.s`
Tests `.cfi_window_save` emission even on x86-64, noting SPARC would be the more natural target but MC coverage exists here. The file is mainly a DW_CFA opcode regression test.
