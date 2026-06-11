# Research: sources/llvm-project/llvm/test/MC/Hexagon/jumpdoublepound.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/jumpdoublepound.s`
Checks that `jump ##label` and predicated compare-new jump forms encode/print correctly with double-pound syntax. Important constructs are a plain predicated jump and a packet using `r5.new` in `cmp.gtu`; it depends on label resolution and packet/new-value handling in MC/disassembler. Risk is that only a tiny subset of jump syntax is exercised; study it as a relocation/pretty-print sanity check.
