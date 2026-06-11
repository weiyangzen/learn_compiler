# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-frint-error.s

Source group: `group-006747-ca5413b80601`
Grouped report: `Docs/researches/groups/group-006747-ca5413b80601_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-frint-error.s`
Negative vector-shape test for `frint32z/frint64z/frint32x/frint64x`. It deliberately uses illegal lane arrangements (`4h`, `8b`, `8h`, `16b`) and expects `invalid operand for instruction`. This protects operand-class validation for FEAT_FPToint rounding ops.
