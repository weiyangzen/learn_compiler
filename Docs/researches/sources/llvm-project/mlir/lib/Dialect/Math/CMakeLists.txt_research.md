# Research: sources/llvm-project/mlir/lib/Dialect/Math/CMakeLists.txt

## Purpose
This top-level Math dialect CMake file includes the Math IR and transform subdirectories in the build.

## Important APIs/data structures
The file uses `add_subdirectory(IR)` and `add_subdirectory(Transforms)`. Library definitions are delegated to those directories.

## Control Flow
CMake descends into `IR` first and then `Transforms`, making the dialect target available before transform targets that link against it.

## Dependencies
Direct dependencies are the local child CMake files. There are no direct library dependencies here.

## Integration Points
This file connects the parent dialect build to both Math operation definitions and Math transform passes/patterns.

## Risks
New Math subcomponents must be included directly or via a child directory. Omitting a subdirectory would make the corresponding target invisible to regular builds.

## Test/build signals
CMake configuration should include both child directories. Runtime behavior is validated through the child targets, not this file directly.
