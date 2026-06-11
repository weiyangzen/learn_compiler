# Research: sources/llvm-project/llvm/lib/Transforms/Utils/LoopRotationUtils.cpp

Source group: `group-006692-8fc4e2a609ba`
Grouped report: `Docs/researches/groups/group-006692-8fc4e2a609ba_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/LoopRotationUtils.cpp`
- **Purpose:** Implements bottom-test loop rotation and latch simplification. It turns suitable loops into rotated form by cloning/hoisting header code into the preheader and rethreading CFG, SSA, debug info, alias scopes, dominator state, and MemorySSA.
- **Key symbols:** `LoopRotate` owns the transform state; `processLoop()` sequences `simplifyLoopLatch()` then `rotateLoop()`. Important helpers are `RewriteUsesOfClonedInstructions()`, `profitableToRotateLoopExitingLatch()`, `updateBranchWeights()`, and `InsertNewValueIntoMap()`.
- **Configuration/statistics:** Uses `DEBUG_TYPE "loop-rotate"`, `NumNotRotatedDueToHeaderSize`, `NumInstrsHoisted`, `NumInstrsDuplicated`, and hardcoded `ZeroTripCountWeights` for rotated-loop branch weight redistribution. Behavior is parameterized by `RotationOnly`, `IsUtilMode`, `PrepareForLTO`, `CheckExitCount`, and `MaxHeaderSize`.
- **Dependencies:** Heavily coupled to `LoopInfo`, `DominatorTree`, `ScalarEvolution`, `MemorySSAUpdater`, `AssumptionCache`, `TargetTransformInfo`, `SimplifyQuery`, debug-info utilities, PHI/SSA utilities, and block-splitting/merging helpers.
- **Integration role:** This is a reusable utility entrypoint via `llvm::LoopRotation(...)`, not a pass definition. It assumes canonical loop properties like preheaders and dedicated exits, preserves or repairs LoopSimplify/LCSSA-related structure, and prepares loops for later passes such as unroll/vectorize by making exit counts or latch structure easier to analyze.
- **Notable mechanics:** It hoists loop-invariant, side-effect-free header instructions; clones the rest; eagerly simplifies cloned instructions; repairs outside-loop uses with `SSAUpdater`; duplicates `llvm.experimental.noalias.scope.decl` scopes to avoid cross-iteration aliasing mistakes; and updates branch weights after structural rotation.
- **Risks/study notes:** Profitability is heuristic and sensitive to exit-count reasoning and header size. Correctness depends on meticulous updates to SCEV caches, debug records, PHIs, MemorySSA, and domtree edges. The code explicitly avoids convergent instructions, non-duplicatable headers, some coroutine-sensitive hoists, and loops where repeated rotation would not converge.
