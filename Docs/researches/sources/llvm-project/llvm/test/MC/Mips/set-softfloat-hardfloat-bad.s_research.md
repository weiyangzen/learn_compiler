# Research: sources/llvm-project/llvm/test/MC/Mips/set-softfloat-hardfloat-bad.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/set-softfloat-hardfloat-bad.s`
Negative test for toggling floating-point availability under a target started with `+soft-float`. `.set hardfloat` temporarily permits FP arithmetic, while `.set softfloat` must re-disable it; this guards local override logic for FP feature bits.
