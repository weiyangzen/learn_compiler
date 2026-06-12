# Research: sources/llvm-project/mlir/include/mlir/Transforms/GreedyPatternRewriteDriver.h

## Purpose

`GreedyPatternRewriteDriver.h` declares APIs for applying rewrite patterns greedily until a fixed point or configured limit.

## Important APIs and Data Structures

- `GreedyRewriteStrictness` controls worklist admission: any op, existing/new ops, or only existing ops.
- `GreedySimplifyRegionLevel` controls region simplification: disabled, normal, or aggressive.
- `GreedyRewriteConfig` stores traversal order, region simplification, iteration and rewrite limits, scope, strictness, listener, folding, constant CSE, and full CSE-between-iterations toggles.
- `applyPatternsGreedily(Region &, FrozenRewritePatternSet, config, changed)` rewrites an isolated region.
- `applyPatternsGreedily(Operation *, ...)` applies per-region under an op.
- `applyOpPatternsGreedily(ArrayRef<Operation *>, ...)` rewrites a specific op set and can report all-erased.

## Control Flow

The driver seeds a worklist, performs dead-code elimination/folding as configured, repeatedly applies the highest-benefit matching patterns, simplifies regions, optionally CSEs constants or all expressions, and stops on fixed point or limits. It reports convergence through `LogicalResult` and mutation through optional flags.

## Dependencies

The header depends on `FrozenRewritePatternSet` and associated rewrite infrastructure, plus MLIR operations/regions through declarations from included headers.

## Integration Points

Canonicalization passes, dialect simplification passes, and ad-hoc optimizers use these entry points. `FoldUtils.h` and `CSE.h` behavior is exposed through config toggles.

## Risks

Non-convergent pattern sets can hit iteration/rewrite limits. Strictness and scope settings can exclude operations users expect to simplify. CSE-between-iterations notifies listeners and can affect clients tracking operation identity. Region simplification can change CFG shape.

## Test and Build Signals

Signals include canonicalization tests, convergence-limit tests, strictness/scope tests, listener notification tests, folding/CSE configuration tests, and verifier-clean output for region and operation entry points.
