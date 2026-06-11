# Research: sources/llvm-project/llvm/test/MC/ELF/global-offset.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/global-offset.s`
Checks special-case encoding of `_GLOBAL_OFFSET_TABLE_` references on i386, especially accounting for the instruction-prefix bytes in addends. This is a subtle relocation/addend correctness test for GOTPC style references.
