# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld3h.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld3h.s`
Positive `ld3h` test for SVE/SME. Besides ordinary base and `mul vl` cases, it includes a wraparound list `{ z30.h, z31.h, z0.h }`, which is the most important study note because it proves the parser/printer accept cyclic sequential register ჯგუფs.
