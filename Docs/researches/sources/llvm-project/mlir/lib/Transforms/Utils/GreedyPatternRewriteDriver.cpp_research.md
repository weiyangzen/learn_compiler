# Research: sources/llvm-project/mlir/lib/Transforms/Utils/GreedyPatternRewriteDriver.cpp

## Purpose

This file implements MLIR's greedy pattern rewrite utilities, including `applyPatternsGreedily` for a region and `applyOpPatternsGreedily` for a selected operation set. The driver repeatedly folds, erases trivially dead operations, applies the best available rewrite pattern, and optionally simplifies regions or runs CSE between iterations until it reaches a fixed point or configured limits.

## Important APIs/data structures

- `GreedyPatternRewriteDriver` is the shared base driver. It owns a `PatternRewriter`, `PatternApplicator`, worklist, `GreedyRewriteConfig`, and optional strict-mode filter.
- `Worklist` is a LIFO set-like operation queue backed by a vector plus `DenseMap<Operation *, unsigned>`. Removed entries become `nullptr` and are skipped when popped.
- `RandomizedWorklist` is compiled under `MLIR_GREEDY_REWRITE_RANDOMIZER_SEED` to test order independence by popping random worklist entries.
- `ExpensiveChecks`, under `MLIR_ENABLE_EXPENSIVE_PATTERN_API_CHECKS`, fingerprints operations to catch broken patterns that mutate IR on failure, report success without changing IR, fail verification, or bypass rewriter notifications.
- `RegionPatternRewriteDriver` simplifies every operation in a region, manages iterative region-level convergence, constant CSE, unreachable block erasure, region simplification, and optional inter-iteration CSE.
- `MultiOpPatternRewriteDriver` simplifies only a provided op list and can report whether all originally supplied ops were erased.
- Public entry points are `mlir::applyPatternsGreedily(Region &, ...)` and `mlir::applyOpPatternsGreedily(ArrayRef<Operation *>, ...)`.

## Control Flow

`processWorklist` is the core loop. It pops one operation, erases it if `isOpTriviallyDead`, then tries operation folding when enabled and the op is not `ConstantLike`. Folded attributes are materialized with the op's dialect `materializeConstant`; if all results are materialized, the original op is replaced. If folding does not rewrite the op, the driver asks `PatternApplicator` to match and rewrite with callbacks for debug logging and listener pattern begin/end notifications.

Worklist maintenance happens through rewriter listener callbacks. Inserted and modified operations are added with ancestors up to the configured scope. Erased operations are removed, operands' defining ops may be requeued when use counts become small, and strict-mode sets are updated so the driver respects `GreedyRewriteStrictness`.

The region driver runs iterations. Each iteration clears and repopulates the worklist, optionally using `OperationFolder::insertKnownConstant` to CSE constants before they are processed. It then erases unreachable blocks, processes the worklist, simplifies regions according to `GreedySimplifyRegionLevel`, and optionally runs full CSE. It repeats while any of those steps changed IR. The multi-op driver only seeds the selected ops and processes the worklist once, reporting non-convergence if the rewrite cap leaves pending work.

## Dependencies

This file depends on MLIR rewrite infrastructure (`PatternRewriter`, `PatternApplicator`, `FrozenRewritePatternSet`), IR verification/fingerprinting, dominance, side-effect interfaces for deadness, `OperationFolder`, region utilities (`eraseUnreachableBlocks`, `simplifyRegions`), and CSE (`eliminateCommonSubExpressions`). LLVM dependencies provide containers, debug logging, tracing actions, and optional randomization.

## Integration Points

The public functions are generic transform entry points used by canonicalization and other MLIR passes. The driver is tightly integrated with `RewriterBase::Listener`: it both receives IR mutation events to maintain the worklist and forwards events to any listener configured in `GreedyRewriteConfig`. It also integrates with MLIR action tracing through `GreedyPatternRewriteIteration`, allowing tooling to observe each iteration.

`FoldUtils.cpp` is a direct integration point for constant CSE during region simplification. `CSE` and `RegionUtils` are optional second-stage simplifiers between greedy pattern rounds.

## Risks

Convergence is controlled by `maxIterations` for region mode and `maxNumRewrites` for worklist processing. Bad patterns can still cause non-convergence or repeated rewrites, so bounded recursion flags, strict mode, debug logging, and expensive checks are important safeguards. Folding constant-like ops is intentionally skipped to avoid rematerialization loops.

Scope handling is subtle. The driver assumes region-level rewrites are inside an isolated-from-above parent and rejects erasing the scope parent in debug builds. Worklist ancestor traversal must stop at scope boundaries to avoid rewriting outside the configured region. Strictness is also important: in non-`AnyOp` modes, newly inserted operations are only eligible when configured as `ExistingAndNewOps`.

## Test/build signals

Build signals are MLIR transform and rewrite library targets that compile this file with and without optional expensive checks/randomization macros. Runtime signals include canonicalizer tests, greedy rewrite tests with folding enabled/disabled, constant CSE cases, unreachable CFG cleanup, strict-mode behavior, listener notification tests, and non-convergence tests that hit configured rewrite or iteration limits. Expensive pattern API checks provide strong debug-only signals by verifying IR and comparing operation fingerprints around pattern applications.
