# Research: sources/llvm-project/llvm/test/MC/ARM/armv8.3a-js.s

Source group: `group-006903-a84790245c15`
Grouped report: `Docs/researches/groups/group-006903-a84790245c15_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/armv8.3a-js.s`
Purpose: validates `vjcvt.s32.f64` availability only with Armv8.3-A plus FP ARMv8 support. Important config: both ARM and Thumb triples, `-mattr=+v8.3a,+fp-armv8`, and negative runs for missing v8.3a or missing FP; integration role: feature-combination gating for a specific FP conversion instruction; risk/study note: the second example intentionally shifts to higher-numbered registers to catch register-field encoding, not just feature checks.
