# Research: sources/llvm-project/llvm/lib/Transforms/Utils/BreakCriticalEdges.cpp

Source group: `group-006686-c9264218e702`
Grouped report: `Docs/researches/groups/group-006686-c9264218e702_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/BreakCriticalEdges.cpp`
- Purpose: pass and utility implementation for splitting critical edges by inserting intermediate blocks, with optional updates to dom/postdom trees, loop info, MemorySSA, and profile analyses.
- Important symbols: legacy/new PM pass wrappers call `SplitAllCriticalEdges`; `SplitCriticalEdge()` guards then forwards to `SplitKnownCriticalEdge()`; `SplitKnownCriticalEdge()` creates the new block, rewrites destination PHIs, optionally merges identical edges, and updates analyses; `SplitIndirectBrCriticalEdges()` handles the special indirectbr+PHI case by splitting the target block body and cloning PHIs.
- Configuration/behavior knobs: controlled via `CriticalEdgeSplittingOptions` flags such as `MergeIdenticalEdges`, `IgnoreUnreachableDests`, `PreserveLoopSimplify`, `PreserveLCSSA`, and `KeepOneInputPHIs`.
- Dependencies: built on `BasicBlockUtils`, CFG analysis, dom/postdom trees, `LoopInfo`, `MemorySSAUpdater`, and optionally `BranchProbabilityInfo`/`BlockFrequencyInfo` for indirectbr splitting.
- Integration role: generic CFG normalization utility and pass; preserves dominator/loop analyses when possible and claims `LoopSimplifyID` preservation in the legacy pass.
- Risks: generic splitting refuses EH pads and `IndirectBrInst`; preserving loop-simplify can require extra exit splitting and may bail out if indirect branches are involved; PHI rewrites plus identical-edge merging are subtle and analysis updates must match CFG mutations exactly.
- Study notes: `SplitKnownCriticalEdge()` is the main path for ordinary edges; `SplitIndirectBrCriticalEdges()` is a separate specialized algorithm because indirectbr predecessors and PHI-only target blocks need cloning rather than simple edge insertion.
