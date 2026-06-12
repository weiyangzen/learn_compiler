# Research: sources/llvm-project/mlir/include/mlir/Dialect/Bufferization/CMakeLists.txt

## Purpose
Adds Bufferization include subdirectories to the MLIR build.

## Important APIs/Data Structures
Contains `add_subdirectory(IR)`, `add_subdirectory(Transforms)`, and `add_subdirectory(TransformOps)`.

## Control Flow
CMake descends into the Bufferization IR, transform pass, and transform op directories so their TableGen products are configured.

## Dependencies
It depends on those child directories existing and providing their own CMake targets.

## Integration Points
This file is the top-level include-side CMake aggregator for Bufferization generated headers.

## Risks
Omitting a child directory causes generated includes for that area to be unavailable even if source files exist.

## Test/Build Signals
CMake configuration reaching all three subdirectories and successful generation of Bufferization IR/pass/transform-op includes validate it.
