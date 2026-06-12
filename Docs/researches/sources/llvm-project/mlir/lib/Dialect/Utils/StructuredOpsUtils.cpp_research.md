# Research: sources/llvm-project/mlir/lib/Dialect/Utils/StructuredOpsUtils.cpp

## Purpose
Provides helper predicates and cloning utilities for structured operations, particularly recognition of common matmul-like indexing-map layouts.

## Important APIs/data structures
Predicates include `isRowMajorMatmul`, `isColumnMajorMatmul`, `isRowMajorBatchMatmul`, `isVecmat`, `isBatchVecmat`, `isMatvec`, and `isBatchMatvec`. Utility APIs include `clone`, `cloneWithoutRegions`, and `getPrunedAttributeList`.

## Control Flow
Each layout predicate first checks the number of indexing maps, result ranks, and input counts. It then derives semantic dimension expressions from the provided maps, constructs the expected canonical map array, and compares it to the input. `clone` builds an `OperationState`, clones all regions with an `IRMapping`, and creates the operation. `cloneWithoutRegions` creates empty regions only. Attribute pruning builds a string set of elided attributes and copies the remaining attributes.

## Dependencies
Depends on structured ops utility headers, affine maps, builders, builtin attributes, IR mapping, generated dialect utility enums, and LLVM string sets.

## Integration Points
Used by Linalg or structured-op transformations to identify contraction layouts, clone operations while changing operands/result types, and filter attributes during rewrites.

## Risks
The layout predicates require exact affine map equality after reconstruction; semantically equivalent but syntactically different maps may not match. Cloning copies attributes wholesale and relies on callers to provide valid replacement operands/result types.

## Test/build signals
Tests should cover positive and negative map recognition for all supported layouts, cloning with and without regions, and attribute pruning. Build signal is inclusion in `MLIRDialectUtils`.
