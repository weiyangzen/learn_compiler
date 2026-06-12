# Research: sources/llvm-project/mlir/include/mlir/Dialect/Func/IR/CMakeLists.txt

## Purpose
Defines TableGen generation for Func dialect operation and dialect declarations plus documentation.

## Important APIs/Data Structures
Uses `LLVM_TARGET_DEFINITIONS FuncOps.td`, `mlir_tablegen` for `FuncOps.h.inc`, `FuncOps.cpp.inc`, `FuncOpsDialect.h.inc`, and `FuncOpsDialect.cpp.inc`, target `MLIRFuncOpsIncGen`, and op documentation generation.

## Control Flow
CMake generates the C++ op and dialect declaration/definition fragments consumed by Func headers and implementations.

## Dependencies
Depends on local `FuncOps.td` and MLIR TableGen CMake macros.

## Integration Points
Generated files are included by `FuncOps.h` and Func dialect implementation sources.

## Risks
Generated include names must match header includes. Missing target dependencies can surface as parallel build failures.

## Test/Build Signals
Build signals are generated Func op/dialect includes and docs. Parser/printer tests validate generated operation metadata.
