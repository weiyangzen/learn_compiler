# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/LICM.cpp

Source group: `group-006675-bedaa6f82615`
Grouped report: `Docs/researches/groups/group-006675-bedaa6f82615_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/LICM.cpp`
Purpose: implementation of Loop Invariant Code Motion for both legacy and new pass managers, plus loop-nest mode. It hoists loop-invariant instructions to preheaders, sinks loop-only-used values to exits, and promotes loop-local memory to scalars when safe.

Important symbols/configuration:
- Pass wrappers: `LegacyLICMPass`, `LICMPass`, `LNICMPass`.
- Main engine: `LoopInvariantCodeMotion::runOnLoop`.
- Tuning flags: `disable-licm-promotion`, `licm-control-flow-hoisting`, `licm-force-thread-model-single`, `licm-max-num-uses-traversed`, reassociation limits, `licm-mssa-optimization-cap`, `licm-mssa-max-acc-promotion`.
- Stats track sinking/hoisting/promotion/reassociation/block cloning.
- Core movement routines: `sinkRegion`, `hoistRegion`, `sink`, `hoist`, `moveInstructionBefore`, `eraseInstruction`.
- Legality/profitability gates: `canSinkOrHoistInst`, `canHoistLoad`, `isSafeToExecuteUnconditionally`, `noConflictingReadWrites`, `pointerInvalidatedByLoop`.
- Promotion path: `collectPromotionCandidates`, `promoteLoopAccessesToScalars`, `LoopPromoter`.
- Arithmetic/GEP canonicalization helpers: `hoistMinMax`, `hoistGEP`, `hoistAdd/Sub`, `hoistMulAddAssociation`, `hoistBOAssociation`, `hoistSubAddAssociation`.
- `ControlFlowHoister`: optional CFG duplication framework to hoist conditional branches/PHIs.

Dependencies:
- Requires `MemorySSA`; pass errors out without it in new PM.
- Uses `LoopInfo`, `DominatorTree`, `ScalarEvolution`, `AssumptionCache`, `TargetLibraryInfo`, `TargetTransformInfo`, `OptimizationRemarkEmitter`, alias analysis.
- Promotion uses `SSAUpdater`, `AliasSetTracker`, `PredIteratorCache`, `LoadAndStorePromoter`.
- Safety depends on `ICFLoopSafetyInfo` / `LoopSafetyInfo`, funclet coloring, coroutine checks, and unwind visibility helpers.

Integration role:
- Canonical middle-end loop pass that both simplifies loops for later optimization and exposes scalar opportunities by moving memory/control flow.
- Expects loops in LCSSA and preserves/revalidates LCSSA after transformations; may call `formLCSSARecursively`.
- Updates MemorySSA incrementally through `MemorySSAUpdater`, and preserves MemorySSA in pass results.
- Supports both regular LICM and loop-nest LICM; loop-nest mode changes sinking behavior and some use checks.

Risks:
- Safety logic is dense: speculation, aliasing, unwind visibility, thread-local assumptions, funclets, atomics, coroutine suspend blocks, invariant metadata, and MemorySSA caps all affect legality.
- Promotion is especially subtle: it distinguishes hoistability of loads from safety of inserting stores on exits; incorrect reasoning here would violate memory model or faulting behavior.
- Control-flow hoisting duplicates blocks and rewires dominators/preheaders; correctness depends on tight DT/LI/MSSA maintenance.
- Some compile-time/precision tradeoffs are explicit (`SetLicmMssaOptCap`, promotion access cap), so behavior can intentionally become conservative or imprecise.

Study notes:
- Start with `runOnLoop` to see overall phase order: sink -> hoist -> promote -> LCSSA repair.
- For legality, read `canSinkOrHoistInst` together with `canHoistLoad`, `pointerInvalidatedByLoop`, and `isSafeToExecuteUnconditionally`.
- For scalar promotion, trace `collectPromotionCandidates` into `promoteLoopAccessesToScalars`; it captures most of LICM’s memory reasoning.
- Arithmetic reassociation is a second, more local subsystem layered on top of basic LICM; treat it separately from the core motion logic.
