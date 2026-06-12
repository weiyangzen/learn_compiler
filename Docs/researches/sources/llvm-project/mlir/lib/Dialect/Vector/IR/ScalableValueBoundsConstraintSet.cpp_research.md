# Research: sources/llvm-project/mlir/lib/Dialect/Vector/IR/ScalableValueBoundsConstraintSet.cpp

## Purpose
Implements scalable value-bounds reasoning for Vector dialect values involving `vscale`, returning bounds that are either constant or a constant multiple of `vscale`.

## Important APIs/data structures
`ConstantOrScalableBound::getSize` decodes an affine map into `BoundSize`, accepting either a single constant or `s0 * cst`/`cst * s0`. `ScalableValueBoundsConstraintSet::computeScalableBound` constructs and solves a specialized value-bounds constraint set with configured `vscaleMin` and `vscaleMax`.

## Control Flow
`computeScalableBound` inserts the starting value/dimension, processes the worklist, rejects empty constraints, projects out all variables except `vscale` and the starting point, removes anonymous and local variables, checks only expected columns remain, extracts slice lower/upper bounds, and returns the requested equal/lower/upper affine bound if valid.

## Dependencies
Depends on `ScalableValueBoundsConstraintSet` declarations, affine expressions/maps, Presburger bound types, and the generic `ValueBoundsConstraintSet` machinery inherited by the scalable set.

## Integration Points
Used by Vector dialect analyses that need bounds in terms of runtime scalable-vector length. It pairs with the external value-bounds model for `vector.vscale`.

## Risks
Projection must preserve the starting point and vscale consistently; any unsupported remaining variable causes failure. `getSize` only recognizes simple constant times one symbol and rejects more complex affine forms.

## Test/build signals
Tests should cover constant bounds, scalable multiple bounds, lower/upper/equality requests, invalid affine forms, vscale min/max constraints, and cases with unprojectable dependencies.
