# Research: sources/llvm-project/llvm/lib/Transforms/IPO/LoopExtractor.cpp

Source group: `group-006648-39973d51f6db`
Grouped report: `Docs/researches/groups/group-006648-39973d51f6db_research.md`

## `sources/llvm-project/llvm/lib/Transforms/IPO/LoopExtractor.cpp`
- Purpose: extracts loops into separate helper functions, primarily as a debugging/bugpoint-oriented transform rather than a normal optimization.
- There are both legacy and new-PM wrappers. The shared `LoopExtractor` helper walks module functions, inspects `LoopInfo`/`DominatorTree`, and uses `CodeExtractor` to pull loops into new functions.
- Extraction policy is conservative: it skips `optnone`, empty functions, non-`LoopSimplify` loops, and the degenerate “function is basically only this one loop” wrapper case unless the wrapper has extra control flow or nontrivial exits.
- `extractLoop()` builds `CodeExtractorAnalysisCache`, erases the loop from `LoopInfo` before extraction, and decrements the configured extraction budget `NumLoops`.
- Dependencies: `LoopInfo`, `DominatorTree`, optional `AssumptionCache`, `BreakCriticalEdges`, `LoopSimplify`, and `CodeExtractor`.
- Integration role: `createLoopExtractorPass()` extracts as many as allowed; `createSingleLoopExtractorPass()` limits to one loop. The new-PM pass preserves `LoopAnalysis` only.
- Risks/study notes: this is intentionally not a profitability pass. It mutates the function list while iterating the module, so `runOnModule()` carefully snapshots the original end iterator and loop count.
