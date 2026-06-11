# Research: sources/llvm-project/llvm/test/MC/Mips/got-rel-expr.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/got-rel-expr.s`
Regression test that `%got()` accepts arithmetic expressions, specifically `%got($loc+0x10004)`. The expected object code shows the high offset split across `R_MIPS_GOT16 .data` with immediate `1`, then `%lo(...)` adds `4`. Integration role is expression normalization for GOT relocations.
