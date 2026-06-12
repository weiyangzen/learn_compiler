# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/CMakeLists.txt

## Purpose

This CMake file is the top-level build dispatcher for the MLIR Linalg dialect implementation. It adds the Linalg subdirectories that define IR, transform ops, transformations, and utilities.

## Important APIs/data structures

- `add_subdirectory(IR)` builds the core Linalg dialect library.
- `add_subdirectory(TransformOps)` builds transform-dialect extensions for Linalg.
- `add_subdirectory(Transforms)` builds Linalg transformation passes and patterns.
- `add_subdirectory(Utils)` builds shared Linalg utility code.

## Control Flow

During CMake configuration, this file delegates to the four listed subdirectories in order. There is no runtime control flow; its role is to include the component build definitions in the overall MLIR build graph.

## Dependencies

The file depends on the presence of `IR`, `TransformOps`, `Transforms`, and `Utils` subdirectories with their own CMake definitions. Dependency specifics are declared in those child directories.

## Integration Points

This file is the entry point used when the parent MLIR dialect build includes Linalg. It ensures that core IR, transform operations, pass implementations, and utility libraries are all available to downstream MLIR tools and libraries.

## Risks

Removing or renaming a subdirectory entry can silently exclude a whole Linalg component from builds. Adding a new Linalg component requires updating this dispatcher or another parent build file so the component is reachable.

## Test/build signals

Build signals include CMake successfully descending into all four subdirectories and producing the corresponding Linalg targets. Test signals are indirect: Linalg IR tests, transform-op tests, transform pass tests, and utility-dependent tests must all find their linked libraries.
