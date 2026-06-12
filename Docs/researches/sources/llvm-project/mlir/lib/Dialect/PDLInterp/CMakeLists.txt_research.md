# Research: sources/llvm-project/mlir/lib/Dialect/PDLInterp/CMakeLists.txt

## Purpose

This CMake file is the top-level build entry for the PDL interpreter dialect area. It delegates construction of the actual dialect library to the `IR` subdirectory.

## Important APIs and data structures

- `add_subdirectory(IR)` is the only directive.
- The child directory defines `MLIRPDLInterpDialect`.

## Control flow

CMake descends into `IR` when this directory is included by a parent build file. No target or dependency is declared directly at this level.

## Dependencies

This file has no direct link dependencies. Its only dependency is the presence and correctness of the `IR` subdirectory CMake configuration.

## Integration points

It connects the PDLInterp IR implementation into the larger MLIR dialect build tree. Tools or libraries that need PDL interpreter operations depend on the child target created below this directory.

## Risks

- Additional PDLInterp components placed outside `IR` would not build until this file adds more subdirectories.
- Since this layer is only a delegator, missing library dependencies must be fixed in `IR/CMakeLists.txt`.

## Test/build signals

The main signal is that CMake reaches the `IR` subdirectory and builds `MLIRPDLInterpDialect`. PDL-to-PDLInterp lowering or interpreter tests indirectly validate that this directory is included.
