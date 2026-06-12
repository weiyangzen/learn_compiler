# Research: sources/llvm-project/mlir/include/mlir/Dialect/Tensor/Extensions/ShardingExtensions.h

## Purpose
This header declares the Tensor dialect registration hook for sharding interface external models.

## Important APIs and Data Structures
The public API is `tensor::registerShardingInterfaceExternalModels(DialectRegistry &registry)`. `DialectRegistry` is forward-declared.

## Control Flow
Clients call this function during dialect registry setup. The implementation registers external sharding interface models for Tensor dialect operations.

## Dependencies
The header has minimal dependencies: only MLIR namespace declarations and `DialectRegistry`. The implementation owns the dependencies on sharding interfaces and concrete Tensor ops.

## Integration Points
This is the targeted alternative to `registerAllExtensions` for users that only need Tensor sharding behavior. It allows sharding-related interfaces to live outside core Tensor IR declarations.

## Risks
If a tool expects sharding interfaces but does not call this registration function, interface lookup will fail or behave as unsupported. Keeping the declaration separate reduces core dependencies but makes registration order visible to users.

## Test and Build Signals
Tests should construct a registry, call this function, load Tensor dialect ops, and verify expected sharding interface external models are attached. Build signals are successful compilation/linking of the Tensor extensions implementation.
