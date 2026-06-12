# Research: sources/llvm-project/mlir/unittests/Dialect/Index/CMakeLists.txt

## Purpose
This file defines the Index dialect unittest target.

## Important APIs/Data Structures
It uses `add_mlir_unittest(MLIRIndexOpsTests IndexOpsFoldersTest.cpp)` and links `MLIRIndexDialect`.

## Control Flow
CMake registers `IndexOpsFoldersTest.cpp` as the only source in the target and provides the dialect implementation library.

## Dependencies
The only explicit MLIR dependency is `MLIRIndexDialect`.

## Integration Points
It connects operation-folder tests for the Index dialect to the MLIR unittest build.

## Risks
Any added Index dialect unittest source must be listed here or it will not run.

## Test/Build Signals
Successful linking of `MLIRIndexOpsTests` confirms folder implementations are available.
