# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/JumpThreading.cpp

Source group: `group-006675-bedaa6f82615`
Grouped report: `Docs/researches/groups/group-006675-bedaa6f82615_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/JumpThreading.cpp`
Purpose: main implementation of LLVM’s Jump Threading scalar pass. It folds branches/switches/indirect branches when predecessor-specific facts make destinations known, duplicates small blocks when profitable, and updates CFG/profile/SSA state incrementally.

Important symbols/configuration:
- `JumpThreadingPass::run` / `runImpl`: pass entrypoints for new PM and shared implementation; reject targets with branch divergence.
- Tuning flags: `jump-threading-threshold`, `jump-threading-implication-search-threshold`, `jump-threading-phi-threshold`, `jump-threading-across-loop-headers`.
- Stats: `NumThreads`, `NumFolds`, `NumDupes`.
- Core transforms: `processBlock`, `processThreadableEdges`, `tryThreadEdge`, `threadEdge`, `duplicateCondBranchOnPHIIntoPred`, `maybethreadThroughTwoBasicBlocks`, `threadThroughTwoBasicBlocks`.
- Fact inference helpers: `computeValueKnownInPredecessorsImpl`, `evaluateOnPredecessorEdge`, `replaceFoldableUses`, `getJumpThreadDuplicationCost`.
- Maintenance helpers: `updateSSA`, `cloneInstructions`, `splitBlockPreds`, `updateBlockFreqAndEdgeWeight`, `runExternalAnalysis`, `getOrCreateBPI/BFI`.

Dependencies:
- Heavy use of `LazyValueInfo`, `DominatorTree`/`DomTreeUpdater`, `AliasAnalysis`, `TargetLibraryInfo`, `TargetTransformInfo`.
- Optional profile maintenance via `BlockFrequencyInfo`, `BranchProbabilityInfo`, and branch weight metadata.
- CFG/IR utilities from `BasicBlockUtils`, `Local`, `Cloning`, `SSAUpdater`, `ValueMapper`.
- Guard/assume-aware reasoning via `GuardUtils`; debug info maintenance via `DbgVariableRecord`, atom remapping, redundant dbg cleanup.

Integration role:
- Sits in scalar CFG simplification space, but is profile- and analysis-aware.
- Preserves `LazyValueAnalysis` and `DominatorTreeAnalysis`; explicitly does not claim BPI/BFI preservation yet, though it tries to keep cached instances updated.
- Interleaves canonicalization with enabling transforms: unfolds selects, merges empty blocks, performs load PRE-like simplification, propagates guard conditions, and updates LVI when edges/blocks change.

Risks:
- Correctness relies on careful incremental maintenance of DT/LVI/BPI/BFI and on avoiding unsafe RAUW around guards/assumes; `replaceFoldableUses` exists specifically to avoid mis-replacing earlier uses.
- Loop-header avoidance is heuristic (`findLoopHeaders` via backedges) and comments note limitations if `LoopHeaders` is not populated or perfectly maintained.
- Profitability is threshold-based; duplication cost model is intentionally approximate and may trade compile time/code size against simplification opportunity.
- Several paths special-case unreachable/dead CFG and poison/undef/freeze semantics; these are subtle and easy regression points.

Study notes:
- Read `processBlock` first: it is the dispatch hub and shows pass order.
- Then trace one threading path: `computeValueKnownInPredecessorsImpl` -> `processThreadableEdges` -> `tryThreadEdge` -> `threadEdge` -> `updateSSA`.
- Separate “fold” cases from “duplicate/clone” cases; LLVM uses both depending on whether all predecessors agree or only some do.
- Profile metadata handling is not incidental here; `updatePredecessorProfileMetadata` and `updateBlockFreqAndEdgeWeight` show how CFG simplifications feed branch heuristics.
