# Research: sources/llvm-project/mlir/include/mlir/Dialect/Shard/Interfaces/CMakeLists.txt

## Purpose
Configures TableGen generation for the Shard sharding operation interface.

## Important APIs/data structures
- Uses `ShardingInterface.td` as target definitions.
- Generates `ShardingInterface.h.inc` and `ShardingInterface.cpp.inc`.
- Adds `MLIRShardingInterfaceIncGen`.

## Control flow
CMake invokes TableGen to emit operation-interface declarations and definitions for C++ compilation.

## Dependencies
Depends on MLIR TableGen CMake macros and `ShardingInterface.td`.

## Integration points
Generated includes are used by `ShardingInterface.h` and its implementation.

## Risks
Missing or stale generated interface files break any Shard transform code that includes `ShardingInterface.h`.

## Test/build signals
Successful generation and compilation of interface users is the key signal.
