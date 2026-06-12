# Research: sources/llvm-project/mlir/lib/Dialect/Shard/CMakeLists.txt

## Purpose
This file is the top-level CMake entry point for the MLIR Shard dialect implementation subtree. It wires the Shard interfaces, IR, and transforms subdirectories into the build.

## Important APIs/data structures
The only CMake API used is `add_subdirectory`, invoked for `Interfaces`, `IR`, and `Transforms`.

## Control Flow
CMake enters the interface library first, then the IR dialect library, then the transforms library. This order mirrors the source tree layout and ensures each subdirectory contributes targets to the overall MLIR build graph.

## Dependencies
The file does not declare target dependencies directly. Dependencies are specified in the nested `CMakeLists.txt` files for `MLIRShardingInterface`, `MLIRShardDialect`, and `MLIRShardTransforms`.

## Integration Points
This file integrates the Shard dialect into parent MLIR dialect builds. Omitting any subdirectory would remove that slice of Shard functionality from the build.

## Risks
Because dependency details live in child files, target-order assumptions must stay aligned with the child targets. The interface library links the dialect, and transforms link both, so changing subdirectory order or target names could expose CMake dependency issues.

## Test/build signals
The main signal is successful CMake configuration with all three Shard subtargets present. Build-system tests or package manifests should confirm that IR, interfaces, and transforms are all installed or exported as expected.
