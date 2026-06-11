# Research: sources/llvm-project/llvm/test/MC/ELF/dwarf-loc0.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/dwarf-loc0.s`
Checks that `.loc 0 ...` is legal only in DWARF v5 when file 0 exists, and errors for earlier versions. This is a small but important version-gated line-table rule.
