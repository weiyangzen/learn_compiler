# Research: sources/llvm-project/llvm/lib/Transforms/Utils/LoopUnroll.cpp

Source group: `group-006692-8fc4e2a609ba`
Grouped report: `Docs/researches/groups/group-006692-8fc4e2a609ba_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/LoopUnroll.cpp`
- **Purpose:** Implements the main loop-unrolling utility, including full/partial unroll, post-unroll cleanup, branch-probability repair, LoopInfo/DomTree maintenance, and optional reduction parallelization.
- **Key symbols:** Main entrypoint is `llvm::UnrollLoop(...)`. Supporting routines include `simplifyLoopAfterUnroll()`, `loadCSE()`, `needToInsertPhisForLCSSA()`, `addClonedBlockToLoopInfo()`, `fixProbContradiction()`, `GetUnrollMetadata()`, `getUnrollMetadataForLoop()`, and `canParallelizeReductionWhenUnrolling()`.
- **Configuration/statistics:** `DEBUG_TYPE "loop-unroll"`, stats `NumCompletelyUnrolled`, `NumUnrolled`, `NumUnrolledNotLatch`, and command-line opts `unroll-runtime-epilog`, `unroll-verify-domtree`, `unroll-verify-loopinfo`, `unroll-add-parallel-reductions`.
- **Dependencies:** Uses `LoopInfo`, `DominatorTree`, `ScalarEvolution`, `AssumptionCache`, `TargetTransformInfo`, optional `AAResults`, `OptimizationRemarkEmitter`, metadata/debug utilities, LoopSimplify helpers, runtime-unroll support, and optional MemorySSA construction inside `loadCSE`.
- **Integration role:** This is the central structural transform used by higher-level unroll passes/policies. It expects simplify form and a safe-to-clone loop body, and it explicitly calls back into loop simplification/LCSSA formation when the transform perturbs surrounding loop structure.
- **Notable mechanics:** It clones blocks in DFS/RPO order, rewires PHIs/exit PHIs incrementally, updates domtree as clones are inserted, folds known exiting/non-exiting conditional latches, merges adjacent blocks, simplifies IVs and dead code after unrolling, and can add extra reduction accumulators for some recurrence PHIs.
- **Probability handling:** `fixProbContradiction()` is a substantial local model for repairing branch probabilities when unconditionalized latch behavior proves original profile-derived loop probability wrong for some iterations. It adjusts only latch probabilities and explicitly documents limitations around non-latch exits.
- **Risks/study notes:** This file is analysis-heavy and correctness-critical: SCEV invalidation, LCSSA repair, LoopInfo rewrites, and branch-weight maintenance are tightly interleaved. Multi-exit reasoning is partial, complete unroll can force outer-loop LCSSA repair, and reduction parallelization is intentionally narrow.
