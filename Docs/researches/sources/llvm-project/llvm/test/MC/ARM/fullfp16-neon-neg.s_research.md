# Research: sources/llvm-project/llvm/test/MC/ARM/fullfp16-neon-neg.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/fullfp16-neon-neg.s`
Purpose: negative coverage for NEON FullFP16 instructions when either `fullfp16` or `neon` is missing. Important configuration toggles `+/-fullfp16` and `+/-neon` in both ARM and Thumb; visible instruction families include vector arithmetic, comparisons, conversions, reciprocal/rsqrt helpers, and rounding. Integration role is combined feature checking for vector FP16; study note: the `{{full half-float|NEON}}` regex intentionally tolerates either failing prerequisite first.
