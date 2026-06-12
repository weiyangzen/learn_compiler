# Research: sources/llvm-project/mlir/include/mlir/Dialect/Affine/CMakeLists.txt

## Purpose
Registers Affine dialect include subdirectories with the MLIR build.

## Important APIs/data structures
Uses `add_subdirectory(IR)`, `add_subdirectory(Transforms)`, and `add_subdirectory(TransformOps)`.

## Control flow
CMake descends into each subdirectory so their TableGen targets and docs are generated.

## Dependencies
Depends on each child directory having its own `CMakeLists.txt` with valid MLIR generation rules.

## Integration points
This is the top-level include-side build entry for Affine dialect IR definitions, pass definitions, and Transform dialect extension operations.

## Risks
Omitting a child subdirectory would silently skip generated headers until a dependent target fails later. Adding new include subtrees requires updating this file.

## Test/build signals
A configured MLIR build should generate Affine IR, transform, and transform-op include files. CMake dependency failures in child directories surface through this entry point.
