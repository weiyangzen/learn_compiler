# Research: sources/llvm-project/mlir/lib/Dialect/Async/CMakeLists.txt

## Purpose

`Async/CMakeLists.txt` declares the top-level CMake layout for the MLIR Async dialect. It delegates implementation to the Async IR and Transforms subdirectories.

## Important APIs/data structures

- `add_subdirectory(IR)` adds the Async dialect operation/type implementation.
- `add_subdirectory(Transforms)` adds Async transformation and lowering passes.

## Control Flow

CMake processes this file when entering `mlir/lib/Dialect/Async`. It sequentially adds the `IR` and `Transforms` child directories, which define their own MLIR library targets.

## Dependencies

This file only depends on the child directories existing. Concrete source files, generated headers, and link dependencies are specified by the child CMake files.

## Integration Points

This file connects Async dialect IR and transforms to the larger MLIR build. Downstream MLIR tools get Async support only if these subdirectories are included in the configured build.

## Risks

The main risk is omission: new Async subcomponents require an `add_subdirectory` entry if they live outside `IR` or `Transforms`. Because the file has no target definitions, dependency mistakes are more likely in child CMake files.

## Test/build signals

Build signals are CMake entering both child directories and producing Async dialect and transform targets. There are no direct runtime tests for this file.
