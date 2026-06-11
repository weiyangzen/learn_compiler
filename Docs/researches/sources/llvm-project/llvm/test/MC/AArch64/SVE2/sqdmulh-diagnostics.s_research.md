# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqdmulh-diagnostics.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqdmulh-diagnostics.s`
Negative test for `sqdmulh`, covering indexed-vector register restrictions (`z8`/`z16`), lane limits across `.h/.s/.d`, illegal element-width pairings, some outright invalid indexed `.b` forms, and `movprfx` incompatibility. It is richer than `smulh-diagnostics.s` because the saturating doubling form supports indexed lanes.
