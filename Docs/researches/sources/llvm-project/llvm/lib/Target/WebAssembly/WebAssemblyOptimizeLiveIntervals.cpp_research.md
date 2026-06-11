# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyOptimizeLiveIntervals.cpp

Source group: `group-006607-b98488ad152d`
Grouped report: `Docs/researches/groups/group-006607-b98488ad152d_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyOptimizeLiveIntervals.cpp`
- Purpose: cleans up `LiveIntervals` for post-RA style WebAssembly passes by separating unrelated value-number components into distinct intervals.
- Important symbols/config: pass `WebAssemblyOptimizeLiveIntervals`; calls `LIS.splitSeparateComponents`; updates `WebAssemblyFunctionInfo::FrameBaseVreg`; removes dead `IMPLICIT_DEF`s from function entry.
- Dependencies/integration: requires tracked liveness and `LiveIntervals`; preserves CFG and most other analyses; expects to run after transformations that create multi-def, non-SSA-ish vregs.
- Risks/study notes: frame-base debug tracking is lossy when splits occur; the pass keeps only the last split frame-base vreg. Dead `IMPLICIT_DEF` cleanup is coupled to an earlier irreducible-control-flow workaround.
