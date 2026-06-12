# Research: sources/llvm-project/mlir/lib/Dialect/Tensor/Utils/Utils.cpp

## Purpose
This file implements reusable Tensor dialect utility functions for padding, dynamic dimension extraction, transpose type computation, unit-dimension dropping, and cast-like slice classification.

## Important APIs/data structures
- `createPadHighOp` creates a `tensor.pad` that pads only high dimensions up to a result type or supplied dynamic output dimensions.
- `createDynamicDimValues` collects `tensor.dim` values for dynamic dimensions of a ranked tensor.
- `computeTransposedType` validates a permutation and returns a transposed `RankedTensorType`.
- `dropGivenUnitDims` creates a `tensor.collapse_shape` that removes selected static unit dimensions.
- `isCastLikeInsertSliceOp` and `isCastLikeExtractSliceOp` detect slice operations that only add/drop unit dimensions without changing effective extents.

## Control Flow
`createPadHighOp` initializes zero low/high padding, iterates result dimensions, computes high padding as output dimension minus source dimension with affine apply, and creates `tensor.pad`. Dynamic output dimensions are either all supplied or all omitted. `createDynamicDimValues` scans the ranked tensor shape and emits `tensor.dim` for dynamic entries. `computeTransposedType` rejects non-permutation vectors or rank mismatches, then permutes the shape. `dropGivenUnitDims` asserts all requested drops are static unit dims and builds reassociation groups around kept dimensions. The cast-like checks compare non-dropped dimensions through `ValueBoundsConstraintSet::areEqual` and require dropped dimensions to be size one.

## Dependencies
The file depends on Tensor utility headers, Affine dialect operations, Arith utilities, indexing utilities, and `ValueBoundsOpInterface`. It uses `RankedTensorType::Builder`, MLIR shape helpers, affine folded apply builders, and Tensor slice metadata.

## Integration Points
These helpers are linked through `MLIRTensorUtils` and are available to Tensor transforms and conversions. `createPadHighOp` is useful for padding-to-shape transformations, `computeTransposedType` supports transpose-like ops, and cast-like slice predicates inform bufferization or canonicalization decisions.

## Risks
`createPadHighOp` asserts that either no dynamic output dimensions or all dynamic output dimensions are supplied, so partial dynamic specification is unsupported. `dropGivenUnitDims` assumes at least one kept dimension and only drops static unit dims. The cast-like predicates rely on value bounds proving equality; failure to prove equality makes them return false even for semantically equal dimensions.

## Test/build signals
Tests should cover high padding for static and dynamic result dims, dynamic dim collection, valid and invalid transpose vectors, unit-dim collapse reassociation construction, and cast-like extract/insert classification with static and value-bound-equal dynamic dimensions. Build signals come from `MLIRTensorUtils` linking Affine, Arith, Tensor, and ValueBounds dependencies.
