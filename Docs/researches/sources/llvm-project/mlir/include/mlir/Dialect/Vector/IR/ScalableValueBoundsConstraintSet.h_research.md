# Research: sources/llvm-project/mlir/include/mlir/Dialect/Vector/IR/ScalableValueBoundsConstraintSet.h

## Purpose
`ScalableValueBoundsConstraintSet.h` extends MLIR value-bounds reasoning to handle bounds expressed in terms of vector `vscale`. It allows analyses to compute constant or scalable bounds for values involving `vector.vscale`.

## Important APIs/Data Structures
`detail::ValueBoundsConstraintSet` protected-inherits from `::mlir::ValueBoundsConstraintSet` to hide APIs that are not safe for scalable reasoning. `ScalableValueBoundsConstraintSet` uses `llvm::RTTIExtends` and exposes selected base APIs such as `bound` and `StopConditionFn`.

`ConstantOrScalableBound` wraps an `AffineMap` with at most one parameter, `vscale`, and one result. Its nested `BoundSize` records `baseSize` and whether the size is scalable. `computeScalableBound` is the main static entry point. The class also tracks `vscaleMin`, `vscaleMax`, and the discovered `vector.vscale` SSA value.

## Control Flow
Clients call `computeScalableBound` with a target value/dimension, vscale range, bound type, options, and optional stop condition. The analysis builds a constraint set with conservative semi-affine bounds enabled, discovers a `vector.vscale` op through value-bound interface implementations, and tries to return either a constant affine map or one parameterized by vscale.

## Dependencies
The header depends on Presburger integer relations, Vector ops, and `ValueBoundsOpInterface`. It uses `AffineMap`, `FailureOr`, `Value`, `MLIRContext`, `presburger::BoundType`, and value-bound options from MLIR analysis infrastructure.

## Integration Points
Vector dialect value-bound external models can use `setVscale` when encountering `vector.vscale`. Consumers include transformations that need to prove bounds for scalable vector lengths or legalize vector-length-agnostic loops.

## Risks
`vscaleMin` must be less than or equal to `vscaleMax`; invalid ranges would make bounds unsound. Only one `vscale` value is tracked, matching the dialect's current assumption that scalable dimensions share a single runtime scale. Some inherited value-bound APIs are deliberately hidden because they may ignore scalable semantics.

## Test/Build Signals
Build coverage requires Vector IR and value-bounds analysis headers. Behavioral tests should exercise constant vscale ranges, symbolic vscale bounds, failures for non-representable bounds, and operations implementing `ValueBoundsOpInterface`.
