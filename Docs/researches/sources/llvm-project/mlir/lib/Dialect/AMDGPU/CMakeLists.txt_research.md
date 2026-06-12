# Research: sources/llvm-project/mlir/lib/Dialect/AMDGPU/CMakeLists.txt

## Purpose
Declares the AMDGPU dialect subdirectories.

## Important APIs/data structures
No runtime APIs are defined here. It delegates to `IR`, `Transforms`, and `Utils`.

## Control Flow
CMake invokes `add_subdirectory` for each AMDGPU component directory.

## Dependencies
Dependencies are defined in the nested CMake files rather than at this top level.

## Integration Points
This is the build entry point for AMDGPU dialect libraries in MLIR.

## Risks
Omitting a subdirectory removes that component from the build graph. Adding new AMDGPU component directories requires updating this file.

## Test/build signals
CMake configure should include AMDGPU IR, transform, and utility targets when this directory is traversed.
