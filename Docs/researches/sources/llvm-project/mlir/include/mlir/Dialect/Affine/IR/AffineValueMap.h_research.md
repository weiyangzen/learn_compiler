# Research: sources/llvm-project/mlir/include/mlir/Dialect/Affine/IR/AffineValueMap.h

## Purpose
Declares `AffineValueMap`, a mutable analysis structure pairing an affine map with SSA operands and optional result values.

## Important APIs/data structures
`AffineValueMap` stores a `MutableAffineMap`, operand `Value`s, and result `Value`s. APIs reset state, compose/simplify/canonicalize maps, compute differences, test multiples/dependencies/constants/identity, access operands/results, and compare semantic equality.

## Control flow
Analyses construct value maps from affine ops/bounds, compose incoming affine.apply operations, canonicalize operand lists, then query equality or dependence on values.

## Dependencies
Includes affine maps, operation support, and MLIR values.

## Integration points
Used by dependence analysis, memref access modeling, affine loop bounds, `affine.parallel` bounds, and simplification utilities.

## Risks
The invariant that operands align with affine dim/symbol positions must be preserved after every mutation. Because this is analysis-local mutable state, accidental reuse after IR mutation can produce stale conclusions.

## Test/build signals
Tests should cover composition through affine.apply, canonicalization that drops duplicate/unused operands, value-map difference, semantic equality, and `isFunctionOf`/`isMultipleOf` queries.
