# Research: sources/llvm-project/mlir/lib/Dialect/ArmNeon/CMakeLists.txt

## Purpose
This top-level CMake file wires the ArmNeon dialect directory into the MLIR build.

## Important APIs/data structures
It uses `add_subdirectory` for `IR`, `Transforms`, and `TransformOps`.

## Control Flow
CMake descends into the three ArmNeon subdirectories so that the dialect library, lowering patterns, and transform dialect extension are defined by their own CMake files.

## Dependencies
Dependencies are delegated to the subdirectory CMake files. This file itself only depends on those directories existing.

## Integration Points
Including this directory in the parent MLIR build makes ArmNeon IR, transform patterns, and transform ops available as build targets.

## Risks
If a new ArmNeon component directory is added, this file must include it. If a listed subdirectory is removed or renamed, configuration fails immediately.

## Test/build signals
The build signal is successful CMake configuration through the ArmNeon subtree and successful generation of the subdirectory targets.
