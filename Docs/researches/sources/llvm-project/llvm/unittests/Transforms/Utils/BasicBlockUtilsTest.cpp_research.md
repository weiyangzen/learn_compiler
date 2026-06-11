# Research: sources/llvm-project/llvm/unittests/Transforms/Utils/BasicBlockUtilsTest.cpp

Source group: `group-007269-148a05bbbe6b`
Grouped report: `Docs/researches/groups/group-007269-148a05bbbe6b_research.md`

## `sources/llvm-project/llvm/unittests/Transforms/Utils/BasicBlockUtilsTest.cpp`

- Purpose: regression and behavior tests for CFG/block utility helpers such as unreachable-block removal, edge splitting, critical-edge splitting, landing-pad predecessor splitting, block splitting before PHIs, and coroutine-specific edge classification.
- Important symbols:
  - local helpers `parseIR` and `getBasicBlockByName`.
  - APIs under test: `EliminateUnreachableBlocks`, `SplitEdge`, `splitBasicBlockBefore`, `splitBlockBefore`, `SplitBlockPredecessors`, `SplitAllCriticalEdges`, `SplitIndirectBrCriticalEdges`, `isPresplitCoroSuspendExitEdge`, `printBasicBlock`.
- Dependencies/configuration: exercises interactions with `DominatorTree`, `DomTreeUpdater`, `LoopInfo`, `MemorySSAUpdater`, `PostDominatorTree`, `BranchProbabilityInfo`, `BlockFrequencyInfo`, `AAResults`, and EH/landingpad IR.
- Integration role: verifies these utilities preserve or update analysis state correctly when CFG is rewritten. Several tests explicitly confirm DT/LI/MSSA/PDT validity after transformations.
- Risks:
  - many tests assert structural properties but not full IR equality, so subtle metadata or profile preservation bugs may slip through;
  - EH tests show `SplitEdge` intentionally refuses EH pad edges, a constraint important for callers to respect;
  - `splitBasicBlockBefore` has a debug-only death test for multi-incoming PHIs, highlighting a precondition rather than graceful runtime handling.
- Study notes: `SplitEdge_ex3` and `SplitEdge_ex4` are the highest-value cases for analysis preservation and EH corner cases; `SplitLoopCriticalEdge` shows combined `MergeIdenticalEdges` and `PreserveLCSSA` behavior; `BasicBlockPrintable` documents printable null behavior as `"<nullptr>"`.
