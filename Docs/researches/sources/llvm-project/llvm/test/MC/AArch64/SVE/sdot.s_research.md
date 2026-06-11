# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/sdot.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sdot.s`
Positive `sdot` test; it covers vector-vector and indexed-vector forms for `.s` and `.d` accumulators, with feature gating and unpredicated `movprfx` compatibility. It integrates as canonical dot-product encoding coverage; risk is exact lane-printing stability.
