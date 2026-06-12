# Research: sources/llvm-project/mlir/lib/Dialect/Vector/IR/ValueBoundsOpInterfaceImpl.cpp

## Purpose
Registers an external `ValueBoundsOpInterface` model for `vector::VectorScaleOp`, allowing scalable value-bounds analysis to reason about `vscale`.

## Important APIs/data structures
`VectorScaleOpInterface` derives from `ValueBoundsOpInterface::ExternalModel`. Its `populateBoundsForIndexValue` method detects `ScalableValueBoundsConstraintSet`, constrains equivalent `vscale` values, and initializes min/max bounds for the first encountered `vector.vscale`.

## Control Flow
When bounds are requested for a `VectorScaleOp` result, the model ignores non-scalable constraint sets. If a canonical vscale value already exists, it equates the current result to that expression. Otherwise it constrains the result between `vscaleMin` and `vscaleMax` and records the operation as the set's vscale value.

## Dependencies
Depends on Vector value-bounds implementation headers, scalable constraint set support, Vector ops, and the generic `ValueBoundsOpInterface`.

## Integration Points
`registerValueBoundsOpInterfaceExternalModels` adds a dialect registry extension that attaches the external model to `VectorScaleOp` when the Vector dialect is loaded.

## Risks
The model only contributes to `ScalableValueBoundsConstraintSet`; ordinary value-bounds sets receive no constraints for `vector.vscale`. Correctness depends on all copies of vscale being treated as equivalent within the scalable set.

## Test/build signals
Tests should register the external model, compute bounds involving one or multiple `vector.vscale` ops, and verify min/max and equivalence constraints. Build signal is `MLIRVectorDialect`.
