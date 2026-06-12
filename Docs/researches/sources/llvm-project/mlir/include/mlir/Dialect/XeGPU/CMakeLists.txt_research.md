# Research: sources/llvm-project/mlir/include/mlir/Dialect/XeGPU/CMakeLists.txt

## Purpose
This CMake file connects the XeGPU include directory to its `IR`, `Transforms`, and `TransformOps` subdirectories.

## Important APIs/Data Structures
It uses three `add_subdirectory` calls: `IR`, `Transforms`, and `TransformOps`. There are no direct C++ or TableGen declarations in this file.

## Control Flow
CMake processes the three subdirectories in order, making dialect IR generation available before transforms and transform ops in the include tree.

## Dependencies
It depends on the existence of the three child CMake directories.

## Integration Points
This is the parent hook that adds XeGPU dialect IR and transformation definitions to the MLIR build.

## Risks
Omitting any subdirectory would drop generated headers or transform support for that layer. Ordering could matter if later subdirectories depend on generated IR includes.

## Test/Build Signals
CMake configure should discover all three subdirectories and their targets.
