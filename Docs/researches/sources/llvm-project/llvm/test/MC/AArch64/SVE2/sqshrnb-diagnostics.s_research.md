# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqshrnb-diagnostics.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqshrnb-diagnostics.s`
Negative test for `sqshrnb`, verifying valid narrowing-right-shift immediate bands, invalid width combinations, and `movprfx` incompatibility. It is the non-rounding signed narrowing baseline for the later `sqrshr*` family.
