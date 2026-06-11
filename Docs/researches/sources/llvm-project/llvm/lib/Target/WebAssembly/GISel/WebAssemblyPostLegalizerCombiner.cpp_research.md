# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/GISel/WebAssemblyPostLegalizerCombiner.cpp

Source group: `group-006603-1fdfac4f3f63`
Grouped report: `Docs/researches/groups/group-006603-1fdfac4f3f63_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/GISel/WebAssemblyPostLegalizerCombiner.cpp`
- Purpose: post-legalization GlobalISel combiner pass for Wasm generic MIs, intended to preserve legality.
- Important logic: generated rule machinery comes from `WebAssemblyGenPostLegalizeGICombiner.inc`; the pass wires in `GISelValueTracking`, dominators, and CSE, runs only on legalized functions, and forces single-pass combining (`MaxIterations = 1`, `ObserverLevel::SinglePass`).
- Integration/risk/study notes: legalizer already does DCE, so full DCE is disabled here; optimization is conditional on codegen opt level and `skipFunction`; most behavior is hidden in generated combiner rules, not in this source.
