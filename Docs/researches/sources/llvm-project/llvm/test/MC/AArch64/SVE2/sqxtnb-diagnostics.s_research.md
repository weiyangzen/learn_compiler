# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqxtnb-diagnostics.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqxtnb-diagnostics.s`
Negative test for `sqxtnb`, focused on illegal narrowing width pairs and `movprfx` incompatibility. There are no immediates, predicates, or lanes here, so the file isolates width validation for the signed narrow-bottom family.
