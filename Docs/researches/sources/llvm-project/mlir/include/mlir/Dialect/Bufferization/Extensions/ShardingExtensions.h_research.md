# Research: sources/llvm-project/mlir/include/mlir/Dialect/Bufferization/Extensions/ShardingExtensions.h

## Purpose
Declares registration for Bufferization external models related to sharding.

## Important APIs/Data Structures
`bufferization::shard_ext::registerShardingInterfaceExternalModels(DialectRegistry &registry)` is the public API.

## Control Flow
Callers add sharding-related bufferization interfaces to a dialect registry before parsing or transforming IR that uses sharding dialect operations.

## Dependencies
It depends on `DialectRegistry`; implementation depends on sharding and bufferization interface definitions.

## Integration Points
Connects sharding operations to Bufferization without making the core Bufferization dialect depend directly on sharding implementations.

## Risks
Forgetting to register the external models makes sharding ops appear non-bufferizable or conservatively unknown. Interface model drift can break bufferization legality.

## Test/Build Signals
Build linkage of the extension implementation and bufferization tests involving sharding ops validate this header.
