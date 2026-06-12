# Research: sources/llvm-project/mlir/include/mlir/Dialect/SparseTensor/Transforms/BufferizableOpInterfaceImpl.h

## Purpose
This header declares the registration entry point for SparseTensor dialect external models of BufferizableOpInterface.

## Important APIs and Data Structures
The only public API is `sparse_tensor::registerBufferizableOpInterfaceExternalModels(DialectRegistry &registry)`. It forward-declares `DialectRegistry` to keep the header minimal.

## Control Flow
Clients call the registration function on a dialect registry before loading/running bufferization so sparse tensor operations can participate in external bufferization interface dispatch.

## Dependencies
The header depends only on the `mlir` namespace and a forward declaration of `DialectRegistry`. The implementation, not this header, depends on bufferization interfaces and sparse tensor operation definitions.

## Integration Points
This is used by tools and pipelines that run one-shot bufferization or sparse tensor bufferization flows. It connects sparse tensor ops to MLIR’s bufferization framework without requiring the interface implementations to live in the core IR op definitions.

## Risks
Forgetting to register the external models can cause sparse tensor ops to be treated as unknown or unsupported by bufferization. Since the header is declaration-only, API changes in the implementation may not be obvious here.

## Test and Build Signals
Signals include successful linking of the implementation library and bufferization tests that require sparse tensor ops to implement BufferizableOpInterface. Tool registration tests should verify the external models are present after calling this function.
