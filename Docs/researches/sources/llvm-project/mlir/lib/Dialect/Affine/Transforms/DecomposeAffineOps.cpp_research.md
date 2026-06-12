# Research: sources/llvm-project/mlir/lib/Dialect/Affine/Transforms/DecomposeAffineOps.cpp

## Purpose
This file implements utility functions that decompose and reorder affine apply expressions into finer-grained affine apply operations. The intent is to expose subexpressions and order operands to improve loop-invariant hoisting and later simplification.

## Important APIs/data structures
Public APIs are `reorderOperandsByHoistability` and `decompose`. The local helper `numEnclosingInvariantLoops` counts loop-like ancestors over which an operand can be hoisted. `createSubApply` creates canonicalized `AffineApplyOp`s for subexpressions of an original map without maximal composition. The implementation uses `AffineBinaryOpExpr`, `AffineMap`, `AffineExpr`, `MutableAffineMap`-style canonicalization helpers, and `LoopLikeOpInterface`.

## Control Flow
`reorderOperandsByHoistability` computes an invariance count for each operand, stably sorts operand positions by descending hoistability, rebuilds the map so all operands are symbols in the new order, simplifies the result expression, canonicalizes map and operands, and updates the op in place. `decompose` accepts only dimensionless `affine.apply` maps whose top-level expression is a reassociable add or multiply with nested binary structure. It peels same-kind RHS subexpressions, sorts them by maximum symbol dependency, creates sub-apply ops, combines them pairwise through a two-symbol binary map, and replaces the original op.

## Dependencies
The file depends on affine IR, affine transform utility declarations, MLIR pattern rewriting, loop-like interfaces through parent operation queries, LLVM small-vector helpers, and debug logging support.

## Integration Points
These functions are utility entry points for affine decomposition patterns or passes defined elsewhere. They produce additional `affine.apply` operations that canonicalization and LICM can optimize more effectively.

## Risks
`decompose` intentionally handles only dimensionless maps and only add/mul reassociation. It will not split expressions involving division-like operations or mixed unsupported top-level forms. Reordering changes operand ordering and expression structure, so it relies on affine simplification preserving semantics. Creating finer-grained ops can increase IR size if not followed by profitable hoisting or canonicalization.

## Test/build signals
Tests should cover hoistability-based operand reordering, add and multiply decomposition, unsupported maps with dims, terminal expressions, mixed binary kinds, local canonicalization, and preservation of affine semantics. Build coverage is through affine IR and transform utility linkage.
