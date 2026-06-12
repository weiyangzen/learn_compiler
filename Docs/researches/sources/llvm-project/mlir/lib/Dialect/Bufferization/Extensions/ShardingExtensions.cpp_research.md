# Research: sources/llvm-project/mlir/lib/Dialect/Bufferization/Extensions/ShardingExtensions.cpp

## Purpose
Registers sharding-interface external models for selected Bufferization dialect operations.

## Important APIs/data structures
Defines `mlir::bufferization::shard_ext::registerShardingInterfaceExternalModels(DialectRegistry &)`. It attaches `IndependentParallelIteratorDomainShardingInterface` to `AllocTensorOp` and `DeallocTensorOp`, and `ElementwiseShardingInterface` to `MaterializeInDestinationOp`.

## Control Flow
The function adds a dialect extension callback for `BufferizationDialect`. When that dialect is loaded in an `MLIRContext`, the callback attaches the relevant sharding interface implementations to the op classes.

## Dependencies
Includes Bufferization IR, Shard interface implementations, and `DialectRegistry`. It depends on sharding external model templates from `mlir/Dialect/Shard/Interfaces/ShardingInterfaceImpl.h`.

## Integration Points
This is consumed by the bufferization extension libraries and by `registerAllExtensions`. It lets sharding-aware transforms reason about bufferization ops without hard-coding behavior into the core dialect.

## Risks
Only the three listed ops receive sharding models. If new bufferization ops participate in sharding semantics, they require explicit registration here or in another extension file. The extension assumes the core dialect is loaded through the registry path.

## Test/build signals
Build checks template and dialect dependencies. Runtime tests should register the extension, load `BufferizationDialect`, and query sharding interfaces on `alloc_tensor`, `dealloc_tensor`, and `materialize_in_destination`.
