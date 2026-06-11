# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/luti2.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/luti2.s`
Positive encoding test for `luti2` with `.b` and `.h` destinations and selector lanes at low and high ends. Key configuration is `+lut` with either `+sve2` or `+sme2`, reflecting that the LUT feature is shared across both instruction spaces. It integrates encoder/decoder coverage for table lookup syntax and selector-lane packing; study note: the single-register list is still printed canonically with braces.
