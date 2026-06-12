# Research: sources/llvm-project/mlir/lib/Dialect/Tosa/Utils/ConversionUtils.cpp

## Purpose
Provides shared TOSA conversion utilities for lowering and canonicalization. The file includes loop iterator helpers, value filtering, clamp builders, integer range checks, rank equalization by reshape, shape constant helpers, dense integer attribute conversion, and scatter-index uniqueness checking.

## Important APIs/data structures
- `getNParallelLoopsAttrs`, `condenseValues`, `clampFloatHelper`, and `clampIntHelper` support lowering generation.
- `validIntegerRange` checks signed/unsigned integer representability.
- `EqualizeRanks` inserts `tosa.reshape` for the lower-rank tensor.
- `getTosaConstShape`, `convertFromMlirShape`, `getConstShapeValues`, and `convertFromIntAttr` manage TOSA shape constants.
- `hasUniqueConstantScatterIndices` detects duplicate index tuples.

## Control Flow
Rank equalization determines the higher- and lower-rank operands, computes a reshape output shape by suffix-aligning dimensions, creates a `tosa.const_shape`, inserts a `tosa.reshape`, and updates the operand references. Shape helpers build or extract `tosa.const_shape` values. Scatter uniqueness slices the flat index data into batches, sorts each tuple, and rejects duplicates.

## Dependencies
Depends on TOSA ops, TOSA conversion headers, MLIR arith ops, shaped types, builders, and LLVM vector helpers. Rank equalization is consumed by broadcasting transforms in this subset.

## Integration Points
Used by `TosaMakeBroadcastable.cpp`, `TosaReduceTransposes.cpp`, `TosaValidation.cpp`, and broader TOSA lowering paths. The shape helpers are a central bridge between MLIR shaped-type conventions and `!tosa.shape` values.

## Risks
`computeReshapeOutput` supports suffix broadcasting only and rejects conflicting static non-one dimensions. `getConstShapeValues` assumes the `values` attribute exists and is dense on `tosa.const_shape`. Scatter duplicate checking compares each batch independently and assumes the flat data length is divisible by the last dimension.

## Test/build signals
Tests should cover rank equalization for scalar and suffix-compatible shapes, failure on incompatible suffix dimensions, dynamic dimensions, shape constant round-tripping, signed/unsigned integer range checks, clamp helper lowering, and scatter index duplicate detection.
