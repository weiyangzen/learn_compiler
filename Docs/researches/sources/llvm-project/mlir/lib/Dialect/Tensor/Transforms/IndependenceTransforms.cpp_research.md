# Research: sources/llvm-project/mlir/lib/Dialect/Tensor/Transforms/IndependenceTransforms.cpp

## Purpose
This file builds tensor operations whose result shapes or padding are made independent of a given set of values. It is used to replace value-dependent `tensor.pad` or `tensor.empty` dimensions with upper bounds that do not depend on selected operands, then slice back to the original required result.

## Important APIs/data structures
- `buildIndependentOp(OpBuilder &, tensor::PadOp, ValueRange)` constructs an independent pad plus extract slice.
- `buildIndependentOp(OpBuilder &, tensor::EmptyOp, ValueRange)` constructs an independent empty plus extract slice.
- `makeIndependent` computes an independent closed upper bound for an `OpFoldResult`.
- Uses `ValueBoundsConstraintSet`, `AffineMap`, `ValueDimList`, and affine materialization utilities.

## Control Flow
`makeIndependent` returns attributes unchanged; for SSA values it asks `ValueBoundsConstraintSet::computeIndependentBound` for a closed upper bound independent of the supplied values, then materializes that bound as affine IR. The pad builder requires constant padding, computes independent low and high padding, returns the original pad if nothing changed, otherwise creates a larger independent pad and extracts the original result window. The empty builder computes independent sizes, returns the original empty if unchanged, otherwise creates an independent empty and extracts the original sizes from offset zero.

## Dependencies
The file depends on Tensor transform declarations, Tensor IR, Affine dialect operations and affine transform utilities, plus `ValueBoundsOpInterface`. It assumes the queried IR can expose enough value bounds to compute closed upper bounds.

## Integration Points
These helpers are exported through Tensor transform APIs and can be used by transformations that need to hoist or isolate tensor allocation-like operations from specific dependencies. The generated extract slices preserve the original observable result shape while allowing the producer shape to be independent.

## Risks
If value bounds cannot prove a usable independent upper bound, the transformation fails. `tensor.pad` only supports constant padding values here. New independent producers may be larger than the original, so profitability depends on downstream slicing and allocation behavior. The pad path creates affine offset expressions based on old and new low padding and relies on reified original result sizes.

## Test/build signals
Tests should include pad and empty ops with dynamic dimensions dependent on values that can and cannot be bounded, unchanged cases, non-constant padding rejection, and extraction back to original sizes. Build coverage requires Affine and ValueBounds interfaces.
