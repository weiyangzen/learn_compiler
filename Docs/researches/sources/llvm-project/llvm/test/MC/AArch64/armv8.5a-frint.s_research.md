# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-frint.s

Source group: `group-006747-ca5413b80601`
Grouped report: `Docs/researches/groups/group-006747-ca5413b80601_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-frint.s`
Comprehensive positive/gating test for FEAT_FRINT3264 scalar and vector forms. It verifies encodings for `frint32z/64z/32x/64x` across `s`, `d`, `v*.2s`, `v*.2d`, `v*.4s`, and requires feature bit `frint3264` when `v8.5a` is not available. Study note: the file cleanly separates legal scalar/vector spaces from the illegal arrangements covered by the companion error test.
