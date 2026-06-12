# Research: sources/llvm-project/mlir/lib/Conversion/CMakeLists.txt

## Purpose
Serves as the parent CMake dispatcher for MLIR conversion libraries. It enumerates conversion subdirectories so individual lowering libraries are added to the build.

## Important APIs/data structures
The only active CMake API is repeated `add_subdirectory(...)`. Each entry delegates to a conversion-specific target definition.

## Control Flow
During CMake configuration, this file is processed top to bottom and enters each listed conversion folder. The order gives broad build-system discovery order, while actual target dependency order is still governed by per-target dependencies.

## Dependencies
This file has no direct library link dependencies. It depends structurally on every listed subdirectory containing a valid CMake file.

## Integration Points
It connects conversion families including Async, Bufferization, Complex, ControlFlow, ConvertToEmitC, ConvertToLLVM, Func, GPU, MemRef, SCF, SPIR-V, Vector, and target-specific lowerings into the MLIR build.

## Risks
Removing or renaming a subdirectory entry can silently drop a conversion library from the build. Adding a new conversion without adding it here prevents the target from being configured unless another parent includes it.

## Test/build signals
The strongest signal is full MLIR CMake configuration and target discovery. Build failures here usually indicate missing directories, stale subdirectory names, or CMake errors inside a child conversion folder.
