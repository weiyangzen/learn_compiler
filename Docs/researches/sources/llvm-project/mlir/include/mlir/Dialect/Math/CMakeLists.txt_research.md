# Research: sources/llvm-project/mlir/include/mlir/Dialect/Math/CMakeLists.txt

## Purpose
This top-level CMake file wires the Math dialect include tree into the build by adding IR and transform subdirectories.

## Important APIs/data structures
It contains `add_subdirectory(IR)` and `add_subdirectory(Transforms)`. There are no C++ declarations here.

## Control flow
CMake descends into the IR directory for dialect/op generation and into Transforms for pass generation and documentation.

## Dependencies
The file depends on the `IR` and `Transforms` child directories and the MLIR CMake environment used by those child files.

## Integration points
It integrates both Math IR declarations and transform pass declarations with the broader MLIR include build.

## Risks
Adding new Math include subtrees that require generation would need this file updated. Otherwise the file is low risk.

## Test/build signals
Successful CMake configuration and generation of Math IR and transform targets validate this file.
