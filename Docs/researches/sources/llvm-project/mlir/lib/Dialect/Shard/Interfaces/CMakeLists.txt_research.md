# Research: sources/llvm-project/mlir/lib/Dialect/Shard/Interfaces/CMakeLists.txt

## Purpose
This CMake file defines `MLIRShardingInterface`, the library that implements the Shard dialect operation interface behavior used for propagation and partitioning.

## Important APIs/data structures
It uses `add_mlir_library` with `ShardingInterface.cpp` as the source. The target depends on `MLIRShardingInterfaceIncGen`, the generated interface declarations.

## Control Flow
CMake creates the library, exposes the Shard include directory, records the generated interface dependency, and links the public libraries needed by the implementation.

## Dependencies
The target links DialectUtils, IR, Shard dialect, Tensor dialect, and Support. The Shard dialect dependency is required because the interface implementation creates and inspects `shard.shard`, `shard.sharding`, and grid-related objects.

## Integration Points
`MLIRShardingInterface` is consumed by Shard transforms, especially propagation and partition passes. External dialects that implement the sharding interface depend on the generated interface contract and default helpers supplied by this library.

## Risks
Any new implementation dependency in `ShardingInterface.cpp` must be reflected here. Interface generation target names must remain synchronized with TableGen definitions or incremental builds can fail.

## Test/build signals
Successful build verifies generated interface includes and library links. Behavioral tests should instantiate ops implementing the interface and run sharding propagation/partitioning paths that call default interface methods.
