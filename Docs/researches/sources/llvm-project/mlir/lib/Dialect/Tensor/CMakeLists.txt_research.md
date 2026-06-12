# Research: sources/llvm-project/mlir/lib/Dialect/Tensor/CMakeLists.txt

## Purpose

This file is the top-level CMake dispatcher for the MLIR tensor dialect library area. It does not define a target itself; it includes the tensor dialect subdirectories that own extensions, IR, transforms, transform ops, and utilities.

## Important APIs/data structures

- `add_subdirectory(Extensions)` includes tensor dialect external extensions.
- `add_subdirectory(IR)` includes the core tensor dialect IR libraries.
- `add_subdirectory(Transforms)` includes tensor transform libraries.
- `add_subdirectory(TransformOps)` includes tensor transform dialect operations.
- `add_subdirectory(Utils)` includes tensor utility libraries.

## Control Flow

CMake processes each subdirectory in order. The listed order makes `Extensions` and `IR` available before transform and utility subdirectories are processed, although actual target dependencies are still declared in each child CMake file.

## Dependencies

This file has no direct library dependencies. It delegates dependency declarations to child CMake files, including the tensor extension and IR CMake files in this work item.

## Integration Points

The file integrates the tensor dialect subtree into the larger MLIR build. Adding or removing a tensor component subdirectory here controls whether that component participates in configuration.

## Risks

Because this file is only a dispatcher, missing a subdirectory here can silently omit an entire tensor component from the build. Reordering could expose undeclared dependency assumptions in child files.

## Test/build signals

The main signal is that CMake descends into all tensor dialect components without configuration errors. Failures in child targets should be diagnosed in their specific CMake files rather than here.
