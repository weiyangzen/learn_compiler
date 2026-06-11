# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsPreLegalizerCombiner.cpp

Source group: `group-006538-e953a2b77c8c`
Grouped report: `Docs/researches/groups/group-006538-e953a2b77c8c_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsPreLegalizerCombiner.cpp`
Implements a small hand-written GlobalISel pre-legalizer combiner that only handles `G_MEMCPY_INLINE` and extending-load combines, with explicit refusal for non-power-of-two or unsupported unaligned loads. It depends on `CombinerHelper`, `GISelValueTracking`, and `MipsLegalizerInfo`; integration-wise it is intentionally conservative, and the main study note is that optimization is largely disabled here (`EnableOpt` false) in favor of correctness before legalization.
