# Research: sources/llvm-project/mlir/include/mlir/Dialect/AMDGPU/CMakeLists.txt

## Purpose

This CMake file wires the AMDGPU dialect include tree into the build by adding its IR and Transforms subdirectories.

## Important APIs and Data Structures

The file contains `add_subdirectory(IR)` and `add_subdirectory(Transforms)`. The important build structure is the subdivision between AMDGPU IR definitions and AMDGPU transform definitions.

## Control Flow

During CMake configuration, processing this directory recurses into `IR` and `Transforms`, allowing their own CMake files to define TableGen targets, headers, and transform/pass declarations.

## Dependencies

The file depends on CMake's directory processing and on the existence of `IR` and `Transforms` subdirectories in the AMDGPU dialect include tree.

## Integration Points

It integrates AMDGPU dialect headers and generated files into the larger MLIR build system by delegating to the dialect-specific subdirectories.

## Risks

Removing or renaming a subdirectory entry can drop generated AMDGPU IR or transform declarations from the build. Adding new AMDGPU header groups requires corresponding CMake recursion or target updates.

## Test and Build Signals

Build signals include CMake successfully configuring both subdirectories and generated AMDGPU headers being available to consumers. A missing subdirectory or unregistered TableGen target would surface as configuration or include failures.
