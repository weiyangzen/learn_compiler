# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/ConstraintElimination.cpp

Source group: `group-006671-47c7effb09c5`
Grouped report: `Docs/researches/groups/group-006671-47c7effb09c5_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/ConstraintElimination.cpp`
Purpose: function-local scalar pass that proves comparisons or comparison-like intrinsics redundant from dominating facts, then replaces them with constants or simpler ops. It builds an explicit linear constraint system rather than relying on `LazyValueInfo`.

Important symbols/configuration:
- `MaxRows`, `DumpReproducers`, `EliminatedCounter`, `NumCondsRemoved` control solver size, optional repro IR emission, debug gating, and stats.
- `ConditionTy`, `FactOrCheck`, `State`, `StackEntry`, `ConstraintTy`, `ConstraintInfo` are the core data model.
- `ConstraintInfo` owns separate signed/unsigned `ConstraintSystem`s plus value-index maps and cross-system fact transfer.
- `decompose()` and `decomposeGEP()` normalize IR into affine-ish forms with preconditions; supported patterns include no-wrap add/sub/mul/shl, casts, disjoint-or, some GEP offsets, and selected trunc/extend forms.
- `State::addInfoFor()` and `addInfoForInductions()` harvest facts/checks from branches, switches, assumes, min/max, saturating intrinsics, `abs`, overflow intrinsics, `udiv/urem`, non-volatile memory accesses, and some loop induction/header patterns.

Dependencies:
- Heavy use of LLVM analyses: `DominatorTree`, `LoopInfo`, `ScalarEvolution`, `TargetLibraryInfo`, `OptimizationRemarkEmitter`, `ValueTracking`, `MemoryBuiltins`.
- Uses `ConstraintSystem` as the solver backend and `PatternMatch` extensively for IR recognition.
- Reproducer generation depends on cloning/remapping utilities and verifier support.

Integration role:
- `eliminateConstraints()` collects facts/checks, sorts them by dominator DFS order, incrementally pushes/pops constraints with lexical dominance scope, then simplifies `icmp`, `llvm.[su]cmp`, `llvm.[su]{min,max}`, and `ssub_with_overflow`.
- The pass preserves domtree, loop info, scalar evolution, and CFG analyses on change.
- Optional reproducer emission packages successful proofs into synthetic functions under an optimization remark.

Risks:
- Soundness depends on strict gating through no-wrap flags, non-negativity preconditions, dominance ranges, and supported-width checks; mistakes here would miscompile.
- The solver is bounded by `MaxRows`; missed optimizations are expected when systems grow.
- Signed/unsigned transfer logic is order-sensitive, explicitly noted by a FIXME.
- GEP reasoning is intentionally narrow: limited nested-GEP support, single variable-offset cases, and <=64-bit index arithmetic.

Study notes:
- Read `getConstraint()` and `decompose()` first; they define the proof vocabulary.
- Then follow `State::addInfoFor()` to see where facts originate.
- Finally trace `eliminateConstraints()` for the dominance-stack algorithm and `checkAndReplaceCondition()` for the actual rewrite boundary.
