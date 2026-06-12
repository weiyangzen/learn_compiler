# Research: sources/llvm-project/mlir/lib/Dialect/Bufferization/Extensions/CMakeLists.txt

## Purpose
Defines extension libraries for Bufferization dialect external models, currently sharding models and an aggregate all-extensions library.

## Important APIs/data structures
Uses `set(LLVM_OPTIONAL_SOURCES ...)` for optional extension sources. Defines `MLIRBufferizationShardingExtensions` from `ShardingExtensions.cpp` and `MLIRBufferizationAllExtensions` from `AllExtensions.cpp` via `add_mlir_extension_library`.

## Control Flow
CMake first declares optional sources, then creates a sharding extension target with bufferization, IR, and sharding interface dependencies. It then creates the all-extensions target that publicly links the sharding extension library.

## Dependencies
`MLIRBufferizationShardingExtensions` links `MLIRBufferizationDialect`, `MLIRIR`, and `MLIRShardingInterface`. `MLIRBufferizationAllExtensions` links `MLIRBufferizationShardingExtensions`.

## Integration Points
External MLIR tools can link either the granular sharding extension library or the aggregate all-extensions library depending on registration needs.

## Risks
Because these are extension libraries, missing link dependencies may only appear when a tool tries to register external models. New extension sources should be added both to optional sources and a library target.

## Test/build signals
Build validates target definitions and link closure. Dialect registry tests validate that linking the extension library makes external sharding models available.
