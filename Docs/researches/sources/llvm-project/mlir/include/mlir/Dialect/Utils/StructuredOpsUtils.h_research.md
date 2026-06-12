# Research: sources/llvm-project/mlir/include/mlir/Dialect/Utils/StructuredOpsUtils.h

## Purpose
`StructuredOpsUtils.h` provides shared helpers for dialects that model structured operations with iterator types and indexing maps. It supports pattern matching of common structured layouts and cloning/pruning utilities for transformations.

## Important APIs/Data Structures
Matmul-family recognizers include `isRowMajorMatmul`, `isColumnMajorMatmul`, `isRowMajorBatchMatmul`, `isVecmat`, `isBatchVecmat`, `isMatvec`, and `isBatchMatvec`. `findPositionsOfType` collects iterator positions matching a `utils::IteratorType`.

The templated `StructuredGenerator` caches a rewriter, context, location, iterator list, indexing maps, and operation pointer. It provides nested iterator markers `Par` and `Red`, plus `iters` and `layout` predicates for matching structured operation shapes.

Cloning helpers include `clone`, `cloneWithoutRegions`, and a typed `clone<OpT>` wrapper. `getPrunedAttributeList` returns operation attributes while excluding named attributes.

## Control Flow
The recognizers inspect indexing map attributes to classify contraction-like patterns. `StructuredGenerator::iters` compares expected iterator kinds positionally, and `layout` infers affine maps from expression lists before comparing to the operation maps. Clone helpers produce new operations with replacement result types and operands, optionally leaving regions empty.

## Dependencies
The header depends on affine maps, builtin attributes, locations, type ranges, and generated enum declarations from `DialectUtilsEnums.h.inc`. It forward-declares `OpBuilder` and `RewriterBase`, keeping implementation details out of the declaration file.

## Integration Points
Linalg, vector, and other structured-op transformations can use these helpers to recognize matrix multiplication forms and safely clone operations while adjusting operands/results. The generated `utils::IteratorType` enum comes from `StructuredOpsUtils.td`.

## Risks
The recognizers only validate indexing maps, not the arithmetic inside a region, so a structurally matmul-shaped op may still compute different math. `StructuredGenerator` is templated because not every target operation implements the same structured interface, which can hide interface assumptions until instantiation.

## Test/Build Signals
The generated enum include must be produced by TableGen from `StructuredOpsUtils.td`. Behavioral tests are usually structured-op/vector canonicalization or lowering tests that depend on correct matmul-layout recognition and operation cloning.
