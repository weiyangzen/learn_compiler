# Research: sources/llvm-project/mlir/lib/Dialect/X86/CMakeLists.txt

## Purpose
This top-level X86 dialect CMake file adds the IR, Transforms, TransformOps, and Utils subdirectories. It wires all X86 dialect components into the MLIR build.

## Important APIs/data structures
- It uses four `add_subdirectory` calls: `IR`, `Transforms`, `TransformOps`, and `Utils`.

## Control Flow
CMake enters the X86 dialect directory and delegates target definitions to the component subdirectories. The order lists IR first, then transforms, transform ops, and utilities.

## Dependencies
No direct libraries are declared here. Component dependencies are defined in each subdirectory CMake file.

## Integration Points
This file is the build-tree entry point for the X86 dialect. Parent MLIR dialect builds use it to include both the core dialect and its transformation infrastructure.

## Risks
Adding new X86 components requires updating this file or they will not build. Component ordering can matter if subdirectories refer to targets declared earlier.

## Test/build signals
A successful CMake configure that visits all four subdirectories validates this file. Missing target errors would normally surface in delegated CMake files.
