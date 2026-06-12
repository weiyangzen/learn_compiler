# Research: sources/llvm-project/mlir/lib/Dialect/MLProgram/CMakeLists.txt

## Purpose
This top-level MLProgram dialect CMake file wires the dialect's implementation subdirectories into the build. It declares that both IR support and transforms are part of the MLProgram dialect library tree.

## Important APIs/data structures
The file uses only CMake's `add_subdirectory` API. It adds `IR` for dialect/op/type/attribute implementation and `Transforms` for pass and interface implementation.

## Control Flow
CMake configures this directory by descending first into `IR` and then into `Transforms`. Each child directory defines the actual MLIR dialect libraries and their generated-header dependencies.

## Dependencies
The direct dependencies are the local `IR/CMakeLists.txt` and `Transforms/CMakeLists.txt` files. No LLVM or MLIR library is linked directly here.

## Integration Points
This file is the integration point that lets the parent MLIR dialect build include MLProgram IR and transform libraries. Removing either child directory would omit that part of the dialect from normal builds.

## Risks
Because this file contains only subdirectory registration, the main risk is build omission: a new MLProgram component added under this directory will not be configured unless it is added here or under an already-included child directory.

## Test/build signals
The primary signal is CMake configuration and successful build traversal into both child directories. There is no standalone runtime behavior to test for this file.
