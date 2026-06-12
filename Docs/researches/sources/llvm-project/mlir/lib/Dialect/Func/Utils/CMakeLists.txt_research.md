# Research: sources/llvm-project/mlir/lib/Dialect/Func/Utils/CMakeLists.txt

## Purpose
This CMake file defines the Func utility library.

## Important APIs/data structures
The target is `MLIRFuncUtils`, compiled from `Utils.cpp`.

## Control flow
CMake declares the utility source, public header directory, and public link libraries.

## Dependencies
The target links `MLIRFuncDialect`, `MLIRDialect`, `MLIRDialectUtils`, and `MLIRIR`.

## Integration points
Transform ops and other Func-related transformations link this library for reusable helpers that rewrite function signatures, call ops, and declarations.

## Risks
Utility code often sits below transform ops; dependency additions must avoid cycles while still exposing required dialect utilities.

## Test/build signals
Successful build validates utility linkage. Transform op tests that call signature replacement or declaration helpers exercise this library.
