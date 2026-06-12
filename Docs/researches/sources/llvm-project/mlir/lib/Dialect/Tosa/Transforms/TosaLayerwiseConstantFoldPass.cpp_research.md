# Research: sources/llvm-project/mlir/lib/Dialect/Tosa/Transforms/TosaLayerwiseConstantFoldPass.cpp

## Purpose
Defines a TOSA pass that applies layerwise constant folding and canonicalization patterns to a function. It combines TOSA-specific constant folds with every TOSA op canonicalization pattern generated from ODS.

## Important APIs/data structures
- `addOpsCanonicalizations` expands variadic op types and calls `getCanonicalizationPatterns`.
- `populateTosaOpsCanonicalizationPatterns` includes the generated TOSA op list.
- `TosaLayerwiseConstantFoldPass` is the pass adapter and exposes `aggressiveReduceConstant`.

## Control Flow
The pass builds a rewrite set, populates reciprocal, transpose, reduction, and canonicalization patterns, then applies them greedily to the current function. A failed greedy rewrite signals pass failure.

## Dependencies
Depends on TOSA pass population functions from `TosaFolders.cpp`, generated `TosaOps.cpp.inc`, `func::FuncOp`, and `applyPatternsGreedily`.

## Integration Points
Typically runs after constants and shapes are available but before lowering. It is the main consumer of the constant folding pattern population APIs in this subset.

## Risks
Because it registers all canonicalization patterns plus custom folds, interactions can be order-dependent under greedy application. Aggressive reduction can trade smaller compute graphs for larger constants.

## Test/build signals
Build should confirm the generated TOSA op include expands correctly. Tests should verify reciprocal, transpose, reduction folding, canonicalization interaction, and both aggressive and non-aggressive reduction modes.
