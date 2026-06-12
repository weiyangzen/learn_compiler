# Research: sources/llvm-project/mlir/include/mlir/Dialect/SCF/Transforms/BufferizableOpInterfaceImpl.h

## Purpose
Declares registration for SCF external bufferization interface models.

## Important APIs/Data Structures
Exports `scf::registerBufferizableOpInterfaceExternalModels(DialectRegistry &registry)`.

## Control Flow
There is no implementation here. Bufferization setup calls the registration function so SCF ops expose bufferization behavior through external models.

## Dependencies
Forward declares `DialectRegistry` and uses the `mlir::scf` namespace.

## Integration Points
Connects SCF structured regions and loop-carried values to one-shot or dialect bufferization pipelines.

## Risks
If unregistered, tensor values crossing SCF regions may not bufferize correctly or may require fallback handling. Model behavior must track op invariants such as yielded result/iter-arg correspondence.

## Test/Build Signals
Compile signal is successful inclusion. Bufferization tests should cover SCF loops, conditionals, forall shared outputs, and yielded tensors with the external models registered.
