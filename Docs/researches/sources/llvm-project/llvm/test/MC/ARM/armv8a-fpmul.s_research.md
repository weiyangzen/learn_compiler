# Research: sources/llvm-project/llvm/test/MC/ARM/armv8a-fpmul.s

Source group: `group-006903-a84790245c15`
Grouped report: `Docs/researches/groups/group-006903-a84790245c15_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/armv8a-fpmul.s`
Purpose: positive ARM/Thumb encoding test for FP16 fused multiply-add/subtract long instructions, plus feature-combination negatives. Important config: requires `+fp16fml,+neon`; negative matrices check missing `fp16fml`, missing `fullfp16`, and missing `neon`; integration role: cross-feature gating and encoding of scalar-lane forms; risk/study note: the error messages intentionally distinguish “NEON” from “full half-float fml” so feature reporting stays precise.
