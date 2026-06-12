# Research: sources/llvm-project/mlir/include/mlir/Dialect/UB/CMakeLists.txt

## Purpose
Adds the UB dialect IR subdirectory to the MLIR dialect include build.

## Important APIs/data structures
Contains a single `add_subdirectory(IR)` directive.

## Control flow
CMake descends into `IR/` where UB dialect TableGen targets, attributes, ops, interfaces, and docs are configured.

## Dependencies
Depends on the presence of `sources/llvm-project/mlir/include/mlir/Dialect/UB/IR/CMakeLists.txt`.

## Integration points
Connects the top-level UB dialect include directory to the generated IR headers and docs.

## Risks
If omitted, the UB dialect IR generation would not be configured from this directory.

## Test/build signals
CMake configuration should include the `IR` subdirectory and build `MLIRUBOpsIncGen` and related UB interface targets.
