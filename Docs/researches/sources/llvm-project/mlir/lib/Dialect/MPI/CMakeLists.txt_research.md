# Research: sources/llvm-project/mlir/lib/Dialect/MPI/CMakeLists.txt

## Purpose
This top-level MPI dialect CMake file includes the MPI IR implementation directory in the build.

## Important APIs/data structures
The file uses `add_subdirectory(IR)` only. The actual dialect target is defined under `IR`.

## Control Flow
CMake descends into the `IR` child directory during configuration. No source files or libraries are declared at this level.

## Dependencies
The only direct dependency is the local `IR/CMakeLists.txt`. Library dependencies are handled there.

## Integration Points
This file connects the parent MLIR dialect build to the MPI dialect implementation. It is the inclusion point that makes the MPI IR target visible when building the dialect tree.

## Risks
Future MPI subcomponents, such as transforms or conversions, would need to be added here or under an already included subdirectory. Otherwise they will be absent from normal builds.

## Test/build signals
CMake configuration should traverse into `IR`. There is no standalone runtime behavior for this file.
