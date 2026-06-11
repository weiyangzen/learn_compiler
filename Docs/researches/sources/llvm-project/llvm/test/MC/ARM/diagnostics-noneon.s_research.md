# Research: sources/llvm-project/llvm/test/MC/ARM/diagnostics-noneon.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/diagnostics-noneon.s`
Purpose: ensures NEON instructions fail cleanly when `-mattr=-neon`. Important symbols are `vmov d5,d10` and `vmov q4,q5`; integration is feature gating for SIMD register classes; risk is minimal surface area since it checks only the generic “requires: NEON” path.
