# Research: sources/llvm-project/mlir/lib/Dialect/Affine/Transforms/ReifyValueBounds.cpp

## Purpose
This file implements helpers that compute and materialize value bounds as affine expressions or simple fold results. It bridges `ValueBoundsConstraintSet` analysis with affine reification using `affine.apply`, `tensor.dim`, `memref.dim`, constants, or existing SSA values.

## Important APIs/data structures
Public APIs are `reifyValueBound`, `materializeComputedBound`, `reifyShapedValueDimBound`, and `reifyIndexValueBound`. Key data structures include `ValueBoundsConstraintSet::Variable`, `ValueDimList`, `ValueBoundsOptions`, `presburger::BoundType`, `AffineMap`, and `OpFoldResult`.

## Control Flow
`reifyValueBound` calls `ValueBoundsConstraintSet::computeBound` to produce an affine bound map and value/dimension operands, then delegates materialization. `materializeComputedBound` converts value-dim operands into SSA operands: index or integer values are passed through or index-cast, dynamic tensor dimensions become `tensor.dim`, and dynamic memref dimensions become `memref.dim`. It canonicalizes the map and operands, returns an index attribute for single constants, returns an existing operand for single dim/symbol maps, or creates `AffineApplyOp` for general expressions. The shaped-dim and index-value wrappers provide default stop conditions that reify in terms of other SSA values.

## Dependencies
The file depends on affine transforms and IR, arith index casts, memref and tensor dimension ops, Presburger bound types, and the `ValueBoundsOpInterface`.

## Integration Points
These helpers are reusable utilities rather than a pass. They integrate affine materialization with any op implementing value bounds interfaces and are used by transformations that need explicit bounds for dynamic dimensions or index values.

## Risks
Only ranked tensor and memref dynamic dimensions are materializable as dim ops. Signless integer values are index-cast, which must be valid for the intended bound semantics. Static shaped dimensions are expected not to appear as dynamic dim operands. Bound computation can fail, and callers must handle `FailureOr`.

## Test/build signals
Tests should cover constant bounds, direct SSA value bounds, affine.apply materialization, tensor.dim and memref.dim operand creation, signless integer index casts, custom stop conditions, and failed bound computation. Build coverage requires value-bounds interface, affine, arith, tensor, and memref dependencies.
