# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld2b-diagnostics.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld2b-diagnostics.s`
Negative diagnostic test for two-register `ld2b` loads. It nails down visible invariants: `mul vl` immediates must be multiples of 2 in `[-16, 14]`, scalar+scalar addressing forbids shifts, predicates must be `p0..p7`, the vector list must be exactly two sequential same-suffix `z` registers, and post-`movprfx` use is rejected.
