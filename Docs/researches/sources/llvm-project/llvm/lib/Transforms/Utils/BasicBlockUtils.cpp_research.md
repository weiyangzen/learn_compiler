# Research: sources/llvm-project/llvm/lib/Transforms/Utils/BasicBlockUtils.cpp

Source group: `group-006686-c9264218e702`
Grouped report: `Docs/researches/groups/group-006686-c9264218e702_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/BasicBlockUtils.cpp`
- Purpose: core CFG/block surgery library for deleting, merging, splitting, and rewiring basic blocks while optionally updating dominator trees, loop info, MemorySSA, debug records, and EH structure.
- Important symbols: block deletion/unreachability helpers (`emptyAndDetachBlock`, `DeleteDeadBlocks`, `EliminateUnreachableBlocks`); merge helpers (`MergeBlockIntoPredecessor`, `MergeBlockSuccessorsIntoGivenBlocks`); debug cleanup (`RemoveRedundantDbgInstrs` and its scans); split helpers (`SplitEdge`, `SplitCallBrEdge`, `ehAwareSplitEdge`, `SplitBlock`, `splitBlockBefore`, `SplitBlockPredecessors`, `SplitLandingPadPredecessors`, `SplitBlockAndInsertIfThen/Else`, loop-lane helpers); misc helpers like `GetIfCondition`, `InvertBranch`, `FoldReturnIntoUncondBranch`.
- Configuration: hidden `max-deopt-or-unreachable-succ-check-depth` bounds `IsBlockFollowedByDeoptOrUnreachable()`.
- Dependencies: broad integration with CFG utilities, `DomTreeUpdater`, `LoopInfo`, `MemorySSAUpdater`, `MemoryDependenceResults`, `CycleInfo`, debug-info records, EH pad/funclet instructions, and convergent control intrinsics.
- Integration role: foundational utility layer used by many transforms; most routines are analysis-aware and try to preserve/update CFG analyses rather than forcing recomputation.
- Risks: many corner cases around EH pads, indirect branches, loop-simplify/LCSSA preservation, convergence tokens, and duplicated predecessors; misuse without the right updater objects can silently stale analyses. Debug-record pruning also has nontrivial assignment-tracking constraints.
- Study notes: start with the high-value primitives: `MergeBlockIntoPredecessor`, `SplitKnownCriticalEdge` callers, `SplitBlockPredecessors`, and `SplitBlockAndInsertIfThenElse`. The file mixes CFG surgery with debug-info cleanup, so it helps to study those subsystems separately.
