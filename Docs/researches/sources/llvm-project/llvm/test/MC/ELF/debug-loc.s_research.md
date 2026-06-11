# Research: sources/llvm-project/llvm/test/MC/ELF/debug-loc.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/debug-loc.s`
Regression test for line-table size when line numbers move backward (`2`, `4`, `3`), avoiding huge malformed `DW_LNS_advance_line` encodings. It is primarily about compact and correct signed line-delta handling.
