# Research: sources/llvm-project/mlir/lib/Dialect/Affine/IR/ValueBoundsOpInterfaceImpl.cpp

## Purpose
`ValueBoundsOpInterfaceImpl.cpp` registers external `ValueBoundsOpInterface` models for affine index-producing operations and provides a helper for computing constant deltas after affine composition. It lets value-bounds analysis reason about affine apply, min, max, linearize, and delinearize operations.

## Important APIs/data structures
- External models: `AffineApplyOpInterface`, `AffineMinOpInterface`, `AffineMaxOpInterface`, `AffineDelinearizeIndexOpInterface`, and `AffineLinearizeIndexOpInterface`.
- Registration entry point: `registerValueBoundsOpInterfaceExternalModels`.
- Utility: `fullyComposeAndComputeConstantDelta(Value value1, Value value2)`.
- Core analysis type: `ValueBoundsConstraintSet`, including `bound(value)`, `getExpr`, `Variable`, and `computeConstantBound`.
- Affine structures: `AffineMap`, `AffineExpr`, dim/symbol replacement vectors, `OpFoldResult` basis values, and mixed basis accessors.

## Control Flow
Registration adds an affine dialect extension and attaches external models when the affine dialect is loaded. The `affine.apply` model fully composes the map and operands, rewrites the single result expression into constraint-set expressions for each operand, and emits an equality bound. `affine.min` emits upper-bound constraints against every candidate expression, while `affine.max` emits lower-bound constraints against every candidate expression.

The delinearize model derives each result from the linear index and padded basis. Result zero is modeled as a floor division by the product of following basis elements and may be additionally bounded by the outer basis. Later results are modeled with modulo followed by floor division. The linearize model accumulates a row-major-style sum of multi-index components times strides, then optionally adds an upper bound when the op is marked disjoint and has a known outer bound.

`fullyComposeAndComputeConstantDelta` constructs a two-dimension affine map `d0 - d1`, fully composes affine.apply producers into it, and asks `ValueBoundsConstraintSet` for an equality constant bound.

## Dependencies
- Public header `ValueBoundsOpInterfaceImpl.h`.
- `AffineOps.h` for operation classes and affine composition helpers.
- `ValueBoundsOpInterface.h` for external model and constraint-set APIs.
- LLVM `SmallVectorExtras` for mapping values to replacement expressions.

## Integration Points
- The registration function is called by clients that want affine external models available through a `DialectRegistry`.
- Value-bounds analysis can reason about affine results without requiring these interface models to be built into the op class definitions directly.
- Affine composition before constraint insertion improves precision for chains of `affine.apply`.
- `fullyComposeAndComputeConstantDelta` is a reusable helper for analyses/canonicalizations that need to prove two index values differ by a constant after affine composition.

## Risks
- Bounds for min/max are one-sided by design: min gives `value <= candidate`, max gives `value >= candidate`; exact equality requires additional reasoning elsewhere.
- The delinearize and linearize models depend on padded-basis conventions and result ordering; a mismatch with op semantics would make inferred constraints unsound.
- Dynamic or null basis entries limit what can be expressed and may reduce precision.
- The disjoint flag on `affine.linearize_index` is used to add an upper bound; setting that flag incorrectly in IR would mislead value-bounds analysis.
- `fullyComposeAndComputeConstantDelta` asserts both inputs are index-typed and only returns a constant when the constraint set can prove an equality bound.

## Test/build signals
- Build coverage requires `MLIRValueBoundsOpInterface` and affine dialect linkage.
- Registry tests should verify the external models attach when `registerValueBoundsOpInterfaceExternalModels` is added to a `DialectRegistry`.
- Value-bounds tests should cover affine.apply composition, min upper bounds, max lower bounds, delinearize quotient/modulo constraints, linearize stride accumulation, and disjoint upper bounds.
- Delta tests should include equal affine.apply expressions, known constant offsets, non-index rejection by assertion in debug builds, and unknown dynamic cases returning failure.
