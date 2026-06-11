# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8a-fpmul-error.s

Source group: `group-006748-ff7283061e0a`
Grouped report: `Docs/researches/groups/group-006748-ff7283061e0a_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8a-fpmul-error.s`
Negative lane-range coverage for FP16 FMLA/FMLS forms: `fmlal`, `fmlsl`, `fmlal2`, `fmlsl2` with invalid lane indices `8` and `-1`. This test is about exact vector-lane diagnostics rather than feature gating.
