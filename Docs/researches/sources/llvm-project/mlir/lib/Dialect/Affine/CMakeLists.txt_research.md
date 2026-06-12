# Research: sources/llvm-project/mlir/lib/Dialect/Affine/CMakeLists.txt

## Purpose

This `CMakeLists.txt` is the top-level build entry for the MLIR Affine dialect implementation subtree. Its purpose is to delegate build configuration to the Affine dialect subdirectories.

## Important APIs/data structures

There are no C++ APIs or data structures in this file. The important build directives are five `add_subdirectory` calls:

- `Analysis`
- `IR`
- `Transforms`
- `TransformOps`
- `Utils`

## Control Flow

CMake processes this file and descends into each listed subdirectory in order. Each child directory is responsible for declaring libraries, generated sources, dependencies, and tests for its portion of the Affine dialect.

## Dependencies

This file depends on the existence of the five named subdirectories and on their own `CMakeLists.txt` files being valid. It does not directly name LLVM or MLIR libraries.

## Integration Points

This file integrates the Affine dialect's analysis, IR, transformation, transform dialect operation, and utility components into the larger MLIR build. The listed source files in `Analysis` and `IR` are reached indirectly through the corresponding child build definitions.

## Risks

- Removing or renaming any listed subdirectory without updating this file would break CMake configuration.
- Because this file only delegates, build dependency errors for Affine components appear in child directories rather than here.
- Subdirectory order can matter if child CMake files rely on previously declared generated targets or libraries.

## Test/build signals

The main signal is successful CMake configuration of the MLIR Affine dialect subtree. A build that reaches the Affine `Analysis`, `IR`, `Transforms`, `TransformOps`, and `Utils` targets confirms this file is wiring the expected subdirectories.
