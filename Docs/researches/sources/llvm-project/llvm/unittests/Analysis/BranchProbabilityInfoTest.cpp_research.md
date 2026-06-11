# Research: sources/llvm-project/llvm/unittests/Analysis/BranchProbabilityInfoTest.cpp

Source group: `group-007225-671dfd36edd9`
Grouped report: `Docs/researches/groups/group-007225-671dfd36edd9_research.md`

## `sources/llvm-project/llvm/unittests/Analysis/BranchProbabilityInfoTest.cpp`
Exercises `BranchProbabilityInfo` heuristics and mutation support, specifically the unreachable-block heuristic under a very large `switch` fanout and explicit probability swapping after CFG successor reordering. Important symbols are `buildBPI`, `isEdgeHot`, `getEdgeProbability`, and `swapSuccEdgesProbabilities`, with IR built both by parser and manual block/instruction construction. Dependencies are `BranchProbabilityInfo`, `LoopInfo`, `DominatorTree`, core IR classes like `SwitchInst` and `CondBrInst`, and gtest; integration role is to keep BPI stable both as an analysis and as metadata that must be updated when transforms mutate branch successors. Risks are heuristic instability under extreme case counts and stale edge probabilities after `swapSuccessors`; study note: the second test highlights that CFG edits must explicitly synchronize BPI state.
