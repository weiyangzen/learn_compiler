# Research: sources/llvm-project/mlir/lib/Dialect/Bufferization/Extensions/AllExtensions.cpp

## Purpose
Provides a single registration entry point for all Bufferization dialect extensions.

## Important APIs/data structures
Defines `mlir::bufferization::registerAllExtensions(DialectRegistry &registry)`. The only current delegated extension is `shard_ext::registerShardingInterfaceExternalModels`.

## Control Flow
The function receives a dialect registry and forwards it to the sharding-extension registration helper. There is no conditional logic.

## Dependencies
Includes `AllExtensions.h` and `ShardingExtensions.h`. It depends on MLIR's `DialectRegistry` through the public extension headers.

## Integration Points
Tools that want every bufferization extension can call `registerAllExtensions` instead of knowing each extension-specific registration function. It is built into the `MLIRBufferizationAllExtensions` library.

## Risks
This file must be updated when new bufferization extension families are added; otherwise `registerAllExtensions` will not actually mean all extensions. It intentionally avoids registering the core dialect itself.

## Test/build signals
Compilation of `MLIRBufferizationAllExtensions` confirms linkage. Runtime tests should load the all-extensions registration path and verify external sharding interfaces are attached to bufferization ops.
