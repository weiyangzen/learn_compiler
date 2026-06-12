# Research: sources/llvm-project/mlir/include/mlir/Dialect/Affine/IR/ValueBoundsOpInterfaceImpl.h

## Purpose
Declares Affine dialect external models for `ValueBoundsOpInterface` and a helper for constant delta computation after affine composition.

## Important APIs/data structures
`registerValueBoundsOpInterfaceExternalModels(DialectRegistry &registry)` attaches external interface models. `fullyComposeAndComputeConstantDelta(Value value1, Value value2)` returns `FailureOr<int64_t>` for index-typed values.

## Control flow
Clients register models in a dialect registry, then value-bounds analysis can reason about Affine ops. The delta helper fully composes affine.apply chains before building constraints.

## Dependencies
Uses MLIR support, `DialectRegistry`, `Value`, and `FailureOr`; avoids including the full ValueBounds interface in this header.

## Integration points
Used by affine min/max simplification and transform/lowering utilities that need stronger bounds reasoning through affine.apply chains.

## Risks
The helper requires index-typed values. Failure to register external models means generic ValueBounds analysis will miss Affine-specific behavior.

## Test/build signals
Tests should register the models and prove constant deltas through composed affine.apply chains, including cases that must return failure.
