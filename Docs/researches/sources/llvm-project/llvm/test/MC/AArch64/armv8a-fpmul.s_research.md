# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8a-fpmul.s

Source group: `group-006748-ff7283061e0a`
Grouped report: `Docs/researches/groups/group-006748-ff7283061e0a_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8a-fpmul.s`
Positive and negative coverage for ARMv8.2-A FP16 fused multiply long instructions, both vector and lane forms, with feature dependencies on `fp16fml` and `neon` and explicit cases for maximum lane `7` plus nontrivial bit-pattern lane `5`. It integrates parser, encoder, and feature-predicate behavior; study note is that the lane cases are intentionally chosen to catch index-bit permutation bugs.
