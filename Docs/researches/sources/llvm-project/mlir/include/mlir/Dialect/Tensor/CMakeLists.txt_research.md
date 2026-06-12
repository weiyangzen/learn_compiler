# Research: sources/llvm-project/mlir/include/mlir/Dialect/Tensor/CMakeLists.txt

## Purpose
This CMake file wires the Tensor dialect include subtree into the build by adding its IR, Transforms, and TransformOps subdirectories.

## Important APIs and Data Structures
There are no C++ APIs in this file. Its important declarations are `add_subdirectory(IR)`, `add_subdirectory(Transforms)`, and `add_subdirectory(TransformOps)`.

## Control Flow
CMake descends into each Tensor dialect subcomponent so those directories can declare TableGen generation, headers, pass definitions, transform ops, and documentation targets.

## Dependencies
The file depends on the presence of the `IR`, `Transforms`, and `TransformOps` subdirectories and on the surrounding MLIR CMake infrastructure.

## Integration Points
This is the top-level include-side build entry for Tensor dialect components. It ensures Tensor IR definitions and related transform infrastructure are configured when the Tensor dialect include directory is processed.

## Risks
Removing or renaming one of these subdirectories without updating this file breaks CMake configuration. Adding new Tensor include subcomponents requires adding another subdirectory here if they need their own CMake processing.

## Test and Build Signals
The signal is successful CMake configuration and generation for Tensor dialect include targets. A clean build should visit all three subdirectories without missing-path errors.
