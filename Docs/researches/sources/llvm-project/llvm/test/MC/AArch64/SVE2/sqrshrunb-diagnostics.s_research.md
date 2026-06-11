# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqrshrunb-diagnostics.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqrshrunb-diagnostics.s`
Negative parser test for unsigned narrowing `sqrshrunb`, validating the same immediate bands and invalid width combinations as the signed narrowing files, plus `movprfx` incompatibility. This is the unsigned-output variant of the rounding narrowing family.
