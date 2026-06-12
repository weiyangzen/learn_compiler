# Research: sources/llvm-project/mlir/include/mlir/Dialect/ControlFlow/Transforms/BufferizableOpInterfaceImpl.h

## Purpose
Declares registration of ControlFlow external models for bufferization interfaces.

## Important APIs/Data Structures
The public API is `mlir::cf::registerBufferizableOpInterfaceExternalModels(DialectRegistry &registry)`.

## Control Flow
A bufferization pipeline registers the models into a `DialectRegistry`; after that, `cf` ops can participate in `BufferizableOpInterface`-driven analysis and rewriting.

## Dependencies
Depends only on `DialectRegistry` forward declaration and the `mlir::cf` namespace.

## Integration Points
Used by one-shot bufferization and related pipelines when tensors cross block-based control flow.

## Risks
If omitted, tensor values through `cf` terminators may be treated as unknown/unbufferizable operations. Incorrect models can break alias/equivalence propagation across block arguments.

## Test/Build Signals
Compilation validates the declaration. One-shot bufferization tests with branches and region terminators validate registration and semantics.
