# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/GISel/WebAssemblyPreLegalizerCombiner.cpp

Source group: `group-006603-1fdfac4f3f63`
Grouped report: `Docs/researches/groups/group-006603-1fdfac4f3f63_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/GISel/WebAssemblyPreLegalizerCombiner.cpp`
- Purpose: pre-legalization GlobalISel combiner pass for Wasm.
- Important logic: structurally mirrors the post-legalizer combiner, but runs before legalization, uses `CombinerHelper(..., IsPreLegalize=true, ...)`, and enables full DCE because dead generic instructions may still exist.
- Integration/risk/study notes: depends on generated `WebAssemblyGenPreLegalizeGICombiner.inc`; compile-time is bounded by single-pass/no fixed-point iteration, so profitability is secondary to speed.
