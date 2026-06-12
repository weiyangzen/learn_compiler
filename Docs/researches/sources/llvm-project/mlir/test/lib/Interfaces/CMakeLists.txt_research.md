# Research: sources/llvm-project/mlir/test/lib/Interfaces/CMakeLists.txt

## Purpose
This CMake file organizes MLIR interface test support by adding the LoopLikeInterface and TilingInterface test subdirectories.

## Important APIs/Data Structures
- `add_subdirectory(LoopLikeInterface)` includes loop-like interface tests.
- `add_subdirectory(TilingInterface)` includes tiling interface transform-op tests.

## Control Flow
CMake descends into each subdirectory, where the concrete test libraries and generated files are declared.

## Dependencies
This file has no direct link dependencies; dependencies are declared in child CMake files.

## Integration Points
It connects the interface test directories to the parent MLIR test library build.

## Risks
Removing or renaming a subdirectory here disconnects the corresponding test passes from the build.

## Test/Build Signals
Expected signals are that both child directories configure and their test libraries build as part of the MLIR test support tree.
