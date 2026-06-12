# Research: sources/llvm-project/mlir/utils/mbr/CMakeLists.txt

## Purpose
This CMake file wires the MLIR benchmark runner wrapper script into the build tree.

## Important APIs/Data Structures
The only command is `configure_file(mlir-mbr.in ${CMAKE_BINARY_DIR}/bin/mlir-mbr @ONLY)`, which copies/configures an input script into the build `bin` directory.

## Control Flow
CMake evaluates this file during configuration. It expands `@...@` placeholders from `mlir-mbr.in` using `@ONLY` semantics and writes the generated `mlir-mbr` script.

## Dependencies
Depends on CMake variables, especially `CMAKE_BINARY_DIR`, and on the adjacent `mlir-mbr.in` input file outside this work item's listed files.

## Integration Points
The generated `${CMAKE_BINARY_DIR}/bin/mlir-mbr` is the build-tree entry point for the Python `mbr` package.

## Risks
This file does not install Python dependencies or validate that the `mbr` package is importable. Missing or malformed `mlir-mbr.in` would fail at CMake configure time.

## Test/Build Signals
The build signal is a successful CMake configure step producing `bin/mlir-mbr` in the build directory.
