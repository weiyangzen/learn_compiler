# Research: sources/llvm-project/mlir/include/mlir/Dialect/MPI/CMakeLists.txt

## Purpose
This top-level CMake file adds the MPI dialect IR subdirectory to the MLIR include build.

## Important APIs/data structures
It contains a single `add_subdirectory(IR)` command. There are no C++ APIs or data structures in this file.

## Control flow
During CMake configuration, the build descends into `IR`, where dialect, operation, type, attribute, and documentation TableGen targets are created.

## Dependencies
The file depends on the `IR` child directory and its CMake definitions. It also assumes the parent MLIR CMake environment provides needed macros to that child.

## Integration points
This is the integration hook that makes the MPI dialect's generated IR headers available in the broader include build.

## Risks
The only meaningful risk is omission: additional MPI include subdirectories would need to be added here if they require CMake processing.

## Test/build signals
Successful CMake configuration and generation of MPI IR TableGen targets validate the file.
