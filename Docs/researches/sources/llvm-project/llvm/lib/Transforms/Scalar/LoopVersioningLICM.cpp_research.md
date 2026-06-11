# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/LoopVersioningLICM.cpp

Source group: `group-006679-68dccccb0c11`
Grouped report: `Docs/researches/groups/group-006679-68dccccb0c11_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/LoopVersioningLICM.cpp`
- Purpose: enables LICM by loop versioning when alias analysis is too conservative. It clones a loop, inserts runtime memory checks, marks the versioned loop with stronger no-alias assumptions, and dispatches between original and versioned loops.
- Important symbols/config: `LoopVersioningLICM` struct encapsulates legality and execution. Hidden knobs are `licm-versioning-invariant-threshold` and `licm-versioning-max-depth-threshold`. Metadata marker `llvm.loop.licm_versioning.disable` prevents revisiting already-versioned loops.
- Legality model: `legalLoopStructure()` requires simplify form, innermost, single backedge, single exiting block equal to latch, non-parallel annotation, bounded depth, and computable backedge count. `legalLoopInstructions()` rejects throwing, convergent, non-duplicatable memory calls, non-simple loads/stores, read-only loops, missing runtime pointer checks, excessive runtime checks, and loops with too few invariant accesses. `legalLoopMemoryAccesses()` uses `AliasSetTracker` to require some `MayAlias`, reject `MustAlias`, require writes, and attempt a weak type-safety check.
- Key dependencies: `AliasAnalysis`, `LoopAccessInfoManager` and runtime pointer checking from LAA, `ScalarEvolution` for invariance and trip count, `OptimizationRemarkEmitter` for diagnostics, and `LoopVersioning` utility for CFG cloning/check insertion/noalias annotation.
- Integration role: new PM loop pass only. On success it versions the loop, tags both loops to avoid reprocessing, adds a questionable `"llvm.mem.parallel_loop_access"` string to the versioned loop, and then calls `annotateLoopWithNoAlias()`.
- Risks: comments themselves note one check is obsolete under opaque pointers and another metadata use is conceptually wrong because `llvm.mem.parallel_loop_access` belongs on memory instructions, not loops. Profitability is heuristic and based on invariant-memory percentage, not actual hoist count. The pass is deliberately restricted to bottom-tested innermost loops.
