# Research: sources/llvm-project/mlir/include/mlir/Dialect/Async/IR/CMakeLists.txt

## Purpose
Defines generation and documentation for the Async IR dialect operations and types.

## Important APIs/Data Structures
Uses `add_mlir_dialect(AsyncOps async)` and `add_mlir_doc(AsyncOps AsyncDialect Dialects/ -gen-dialect-doc)`.

## Control Flow
CMake drives TableGen over Async ODS files to generate operation, type, and dialect include fragments, then emits dialect documentation.

## Dependencies
It depends on MLIR dialect CMake helpers and the local Async TableGen files.

## Integration Points
Generated Async IR artifacts are consumed by the Async dialect library and public headers.

## Risks
The TableGen stem `AsyncOps` must match generated include names used by `Async.h` and `AsyncTypes.h`.

## Test/Build Signals
Successful generation of Async op/type includes and `AsyncDialect` documentation validates this file.
