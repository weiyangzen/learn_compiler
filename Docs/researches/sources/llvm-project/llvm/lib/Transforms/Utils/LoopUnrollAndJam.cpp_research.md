# Research: sources/llvm-project/llvm/lib/Transforms/Utils/LoopUnrollAndJam.cpp

Source group: `group-006692-8fc4e2a609ba`
Grouped report: `Docs/researches/groups/group-006692-8fc4e2a609ba_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/LoopUnrollAndJam.cpp`
- **Purpose:** Implements unroll-and-jam for a tightly constrained nested-loop shape: unroll an outer loop and fuse duplicated inner-loop bodies into a single jammed inner loop.
- **Key symbols:** Public APIs are `UnrollAndJamLoop(...)` and `isSafeToUnrollAndJam(...)`. Core helpers are `partitionLoopBlocks()`, `partitionOuterLoopBlocks()`, `processHeaderPhiOperands()`, `moveHeaderPhiOperandsToForeBlocks()`, `checkDependency()/checkDependencies()`, `isEligibleLoopForm()`, and `getInnerMostLoop()`.
- **Configuration/statistics:** `DEBUG_TYPE "loop-unroll-and-jam"` with `NumUnrolledAndJammed` and `NumCompletelyUnrolledAndJammed`.
- **Dependencies:** Requires `LoopInfo`, `DominatorTree`, `ScalarEvolution`, `DependenceInfo`, `AssumptionCache`, `OptimizationRemarkEmitter`, `MustExecute`/loop safety info, cloning/remapping helpers, and reuse of `simplifyLoopAfterUnroll()` plus runtime-remainder generation.
- **Integration role:** This is a specialized transform built on the regular unroll infrastructure. It depends on prior canonicalization: loops must be simplified, rotated, single-child nested chains, single exit/exiting block per level, and invariant inner trip count across outer iterations.
- **Notable mechanics:** It partitions each level into `Fore`, `JamLoop/SubLoop`, and `Aft` regions; clones all blocks by iteration; rewires each region separately; moves certain Aft-computed header-PHI operands earlier; and then merges/re-simplifies the resulting CFG.
- **Safety model:** The legality check is strict. It rejects throwing loops, unsupported control-flow layouts, multiple aft blocks in the outer loop, phi-operand move requirements that cross unsafe instructions, and dependence patterns that unroll-and-jam would violate.
- **Risks/study notes:** The implementation is still scoped to essentially one-child loop nests and assumes a very particular CFG staging. Dependence preservation is the core semantic hazard; `DependenceInfo` “confused” results fail closed. The code comments explicitly note current limitations and TODOs around deeper nest support.
