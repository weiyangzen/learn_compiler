# Research: sources/llvm-project/mlir/lib/Dialect/SPIRV/Linking/CMakeLists.txt

## Purpose
This file wires the SPIR-V linking subtree into the MLIR build.

## Important APIs/data structures
It contains a single `add_subdirectory(ModuleCombiner)` directive.

## Control flow
CMake descends into `ModuleCombiner`, where the actual SPIR-V module-combining library is declared.

## Dependencies
There are no direct library dependencies in this file. It delegates all dependencies to the nested CMake file.

## Integration points
This is the build entry point for SPIR-V linking support. Adding more SPIR-V linking components would likely extend this file with additional subdirectories.

## Risks
The file is simple, but removing or renaming the subdirectory entry would silently drop module-combiner build coverage from the SPIR-V linking area.

## Test/build signals
Build configuration should include the `ModuleCombiner` subdirectory and produce its declared MLIR dialect library.
