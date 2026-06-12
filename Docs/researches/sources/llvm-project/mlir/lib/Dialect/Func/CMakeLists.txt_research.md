# Research: sources/llvm-project/mlir/lib/Dialect/Func/CMakeLists.txt

## Purpose
This top-level CMake file includes all Func dialect component subdirectories.

## Important APIs/data structures
It adds `Extensions`, `IR`, `Transforms`, `TransformOps`, and `Utils`.

## Control flow
CMake delegates target definitions to each subdirectory, covering core Func IR, extension registration libraries, transform passes, transform dialect ops, and utilities.

## Dependencies
Dependencies are declared in the nested CMake files.

## Integration points
This is the build-tree entry point for all Func dialect libraries under `mlir/lib/Dialect/Func`.

## Risks
New Func component directories must be added here to participate in the build. The file itself contains no behavioral logic.

## Test/build signals
Successful MLIR configuration/build should visit every listed subdirectory. Missing Func target errors point to nested target definitions or this delegation list.
