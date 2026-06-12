# Research: sources/llvm-project/mlir/lib/Dialect/Tensor/Extensions/CMakeLists.txt

## Purpose

This CMake file defines tensor dialect extension libraries. In this subset, it builds a sharding extension target and an aggregate all-extensions target.

## Important APIs/data structures

- `LLVM_OPTIONAL_SOURCES` lists `AllExtensions.cpp` and `ShardingExtensions.cpp`.
- `add_mlir_extension_library(MLIRTensorShardingExtensions ...)` builds sharding external model registration.
- `add_mlir_extension_library(MLIRTensorAllExtensions ...)` builds the aggregate registration entry point.
- Both targets declare tensor extension include directories.

## Control Flow

CMake first records optional sources, then creates `MLIRTensorShardingExtensions` from `ShardingExtensions.cpp`. It then creates `MLIRTensorAllExtensions` from `AllExtensions.cpp` and links it against the sharding target.

## Dependencies

`MLIRTensorShardingExtensions` publicly links `MLIRTensorDialect`, `MLIRIR`, and `MLIRShardingInterface`. `MLIRTensorAllExtensions` publicly links `MLIRTensorShardingExtensions`. These dependencies correspond to external model attachment for tensor ops and sharding interfaces.

## Integration Points

Consumers can link the narrower sharding extension target when they only need tensor sharding external models, or the aggregate target when they want all tensor extensions registered through one API.

## Risks

If `AllExtensions.cpp` grows to register additional extensions, this target must link the corresponding extension libraries. If `ShardingExtensions.cpp` adds dependencies on additional dialects or interfaces, this CMake file must be updated to avoid link failures.

## Test/build signals

Configuration should produce both extension libraries. Link failures involving tensor dialect, core IR, or sharding interface symbols point to this file. Registration tests should cover both direct sharding registration and aggregate all-extension registration.
