# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/LoopPredication.cpp

Source group: `group-006678-8e268ceea547`
Grouped report: `Docs/researches/groups/group-006678-8e268ceea547_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/LoopPredication.cpp`
Purpose: widens loop-variant guard/range checks into loop-invariant conditions so later passes such as unswitching can predicate the whole loop, and also supports widening certain deopt exits via widenable branches.

Important symbols/configuration:
- Feature flags: `EnableIVTruncation`, `EnableCountDownLoop`, `SkipProfitabilityChecks`, `LatchExitProbabilityScale`, `PredicateWidenableBranchGuards`, `InsertAssumesOfPredicatedGuardsConditions`.
- `LoopICmp` captures a parsed IV-vs-invariant comparison.
- `LoopPredication::parseLoopLatchICmp()` extracts supported latch forms; `widenICmpRangeCheck*()` builds widened conditions for incrementing and decrementing loops.
- `generateLoopLatchCheck()` and `isSafeToTruncateWideIVType()` enable type alignment between latch IVs and guard IVs by safe truncation.
- `predicateLoopExits()` is a second transform: folds analyzeable deopt exits into an external widenable branch and then makes those exits untaken.

Dependencies:
- Uses `ScalarEvolution` extensively for add recurrences, exit counts, truncation, and predicate reasoning.
- Depends on guard utilities (`parseWidenableGuard`, `isGuard`, `isGuardAsWidenableBranch`, `widenWidenableBranch`, `extractWidenableCondition`), `LoopInfo`, `DominatorTree`, `AliasAnalysis`, and optional `MemorySSAUpdater`.
- Inserts IR with `IRBuilder` and `SCEVExpander`, including `freeze` and optional `llvm.assume`.

Integration role:
- Runs as a loop pass and preserves standard loop analyses; preserves `MemorySSAAnalysis` when present.
- Targets canonical single-latch loops with affine IVs and supported predicates/steps.
- Bridges guards/deopt semantics with later scalar passes by making conditions loop-invariant and more hoistable.

Risks:
- The file explicitly avoids circular reasoning from SCEV no-wrap facts derived from the very guards being optimized.
- Legal coverage is intentionally narrow: forward loops with `ult/ule/slt/sle`, reverse loops with `ugt/uge/sgt/sge`, range checks in unsigned-less-than form, step `+1` or `-1` only.
- Profitability is heuristic and branch-weight-based; it may skip loops with other hotter exits.
- Widenable-branch handling must preserve guard shape, and inserted `freeze` is required to avoid UB on poison/undef when hoisting conditions.

Study notes:
- The long header comment is part of the implementation logic; it derives the widened predicates mathematically.
- `isLoopInvariantValue()` is broader than plain SCEV invariance and includes some invariant loads, specifically to break pass-ordering cycles with LICM/unswitching/peeling.
- `predicateLoopExits()` is separate from guard widening and is phrased around deopt profitability plus widenable semantics, not classic guard intrinsics.
