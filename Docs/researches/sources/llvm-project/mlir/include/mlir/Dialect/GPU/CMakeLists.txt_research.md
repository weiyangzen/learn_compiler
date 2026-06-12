# Research: sources/llvm-project/mlir/include/mlir/Dialect/GPU/CMakeLists.txt

## Purpose
Connects the GPU dialect top-level directory to IR, transform, and Transform dialect extension generation.

## Important APIs/Data Structures
Contains `add_subdirectory(IR)`, `add_subdirectory(Transforms)`, and `add_subdirectory(TransformOps)`.

## Control Flow
CMake descends into GPU IR and transformation subdirectories during the root dialect build traversal.

## Dependencies
Depends on the local child directories and their CMake rules.

## Integration Points
This is the parent integration point for GPU op/interface/attribute generation and GPU pass/transform infrastructure.

## Risks
Removing a child directory would omit generated GPU headers or transform/pass declarations needed by downstream builds.

## Test/Build Signals
CMake configure and generated GPU IR/pass/transform targets are the main signals.
