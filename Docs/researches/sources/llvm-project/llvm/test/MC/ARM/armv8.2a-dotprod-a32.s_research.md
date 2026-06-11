# Research: sources/llvm-project/llvm/test/MC/ARM/armv8.2a-dotprod-a32.s

Source group: `group-006903-a84790245c15`
Grouped report: `Docs/researches/groups/group-006903-a84790245c15_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/armv8.2a-dotprod-a32.s`
Purpose: positive/negative A32 coverage for Arm dot-product instructions. Important config: `vudot.u8` and `vsdot.s8` in D/Q and lane forms, many CPU aliases that should imply `+dotprod`, and negative runs with feature removed; integration role: feature propagation from `-mcpu`/`-mattr` into NEON instruction availability and encoding; study note: lane-indexed forms show the split between D-register lane sources and Q-register vector forms.
