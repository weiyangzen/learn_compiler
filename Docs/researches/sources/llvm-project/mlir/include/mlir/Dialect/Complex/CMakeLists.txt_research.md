# Research: sources/llvm-project/mlir/include/mlir/Dialect/Complex/CMakeLists.txt

## Purpose
Connects the Complex dialect top-level include directory to its IR TableGen subdirectory.

## Important APIs/Data Structures
The only build API is `add_subdirectory(IR)`.

## Control Flow
During CMake configuration, control passes to `Complex/IR/CMakeLists.txt`, where op, dialect, attribute, enum, and documentation generation are defined.

## Dependencies
Depends on the `IR` subdirectory existing and containing the Complex dialect CMake rules.

## Integration Points
This is the parent hook that lets the root dialect CMake file include Complex dialect generation.

## Risks
If removed, Complex IR generated headers would not be generated through the dialect include build graph.

## Test/Build Signals
CMake configure and the `MLIRComplexAttributesIncGen`/Complex op generation targets are the main build signals.
