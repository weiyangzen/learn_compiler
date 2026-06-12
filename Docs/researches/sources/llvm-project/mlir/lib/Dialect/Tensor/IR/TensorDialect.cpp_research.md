# Research: sources/llvm-project/mlir/lib/Dialect/Tensor/IR/TensorDialect.cpp

## Purpose

This file initializes the MLIR tensor dialect. It registers tensor operations, installs a permissive inliner interface, and declares promised interfaces for tensor operations whose implementations may be provided by separate libraries.

## Important APIs/data structures

- `TensorInlinerInterface` implements `DialectInlinerInterface` and permits all region and operation inlining for tensor dialect contexts.
- `TensorDialect::initialize` registers generated tensor operations from `TensorOps.cpp.inc`.
- `declarePromisedInterfaces` and `declarePromisedInterface` advertise bufferization, transform, reification, runtime verification, subset, tiling, and value-bounds interfaces for specific tensor ops.

## Control Flow

Initialization first calls `addOperations` with the generated tensor op list. It then adds `TensorInlinerInterface`. Finally, it declares promised interfaces grouped by interface type: bufferization, transform payload replacement, ranked shape reification, runtime verification, subset extraction/insertion, tiling, and value bounds.

## Dependencies

The file includes affine ops, bufferization interface, complex dialect, tensor IR, transform interfaces, runtime verifiable interface, subset interface, and inlining utilities. It depends on generated tensor dialect and op include files.

## Integration Points

The dialect initialization is the central registration point for tensor IR. External libraries such as tensor infer-type, tiling, bufferization, transform, runtime verification, and value-bounds implementations rely on the promised interface declarations made here. The inliner interface integrates tensor dialect regions with MLIR inlining infrastructure.

## Risks

Promised interfaces create a contract: callers may expect external models to be registered later. If an implementation library is not linked or its registration function is not called, interface queries can fail despite the promise. Adding a tensor op that needs an interface requires updating both this declaration list and the implementation library that attaches the model.

## Test/build signals

`MLIRTensorDialect` builds this file and depends on generated `TensorOps` includes. Runtime dialect-loading tests should verify that tensor operations register, inlining is legal, and promised interfaces are visible for the listed tensor ops once their external implementation libraries are registered.
