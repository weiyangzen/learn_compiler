# Research: sources/llvm-project/mlir/lib/Dialect/PDL/CMakeLists.txt

## Purpose

This CMake file is the top-level build entry for the PDL dialect library area. It delegates all actual library construction to the `IR` subdirectory.

## Important APIs and data structures

- `add_subdirectory(IR)` is the only directive.
- The `IR` subdirectory defines the concrete `MLIRPDLDialect` library and its sources.

## Control flow

During CMake configuration, entering this directory immediately descends into `IR`. No target is created at this level, so build behavior is fully controlled by the child `CMakeLists.txt`.

## Dependencies

This file has no direct library dependencies. Its only dependency is the existence of the `IR` subdirectory and its CMake configuration.

## Integration points

It integrates the PDL dialect's IR implementation into the larger MLIR dialect build tree. Parent CMake files can include this directory and rely on the child directory to define the dialect library.

## Risks

- Any future non-IR PDL components added beside `IR` would need additional `add_subdirectory` calls here.
- Because no target is defined here, build failures or missing dependencies must be diagnosed in the child CMake file.

## Test/build signals

The signal for this file is that configuring the MLIR dialect tree reaches `lib/Dialect/PDL/IR` and builds `MLIRPDLDialect`. Parser, verifier, and type tests for PDL indirectly confirm that this directory is included.
