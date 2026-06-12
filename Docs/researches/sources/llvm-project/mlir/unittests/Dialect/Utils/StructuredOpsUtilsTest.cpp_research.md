# Research: sources/llvm-project/mlir/unittests/Dialect/Utils/StructuredOpsUtilsTest.cpp

## Purpose
This file tests structured operation matcher utilities that recognize common contraction indexing patterns from affine map attributes.

## Important APIs/Data Structures
The tested predicates include `isRowMajorMatmul`, `isColumnMajorMatmul`, `isRowMajorBatchMatmul`, `isVecmat`, `isMatvec`, `isBatchMatvec`, and `isBatchVecmat`. Test data is built from `AffineExpr`, `AffineMap`, `AffineMapAttr`, and `ArrayAttr`.

## Control Flow
Each test creates an `MLIRContext`, binds affine dimension expressions, constructs three indexing maps, wraps them in an `ArrayAttr`, and uses gmock `Truly` or `Not(Truly(...))` to assert predicate results. Positive cases vary dimension binding order; negative cases swap operands, use wrong rank/count, or wrong matrix dimension order.

## Dependencies
Dependencies include `StructuredOpsUtils.h`, affine expression/map IR headers, gtest, and gmock.

## Integration Points
These predicates are integration points for passes or transformations that identify matmul-like structured ops from indexing maps rather than operation names.

## Risks
The tests cover exact affine map shapes, not semantic equivalence after arbitrary affine simplification. New accepted forms may require broader matcher tests.

## Test/Build Signals
Passing tests signal stable recognition of row-major, column-major, batched, vector-matrix, matrix-vector, and batched vector contraction layouts, plus rejection of close but invalid patterns.
