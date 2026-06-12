# Research: sources/llvm-project/mlir/include/mlir/Dialect/EmitC/CMakeLists.txt

## Purpose
Connects the EmitC dialect top-level include directory to its IR and transform TableGen subdirectories.

## Important APIs/Data Structures
Contains `add_subdirectory(IR)` and `add_subdirectory(Transforms)`.

## Control Flow
CMake descends into IR generation first and transform pass generation second as part of the root dialect traversal.

## Dependencies
Depends on local `IR` and `Transforms` directories.

## Integration Points
This is the parent integration point for EmitC op/type/attribute/interface and pass generation.

## Risks
Removing either child would omit generated headers required by EmitC dialect users or passes.

## Test/Build Signals
CMake configure and generation of EmitC IR and transform include targets are the main signals.
