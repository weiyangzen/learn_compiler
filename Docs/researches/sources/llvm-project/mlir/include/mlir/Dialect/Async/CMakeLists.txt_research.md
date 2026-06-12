# Research: sources/llvm-project/mlir/include/mlir/Dialect/Async/CMakeLists.txt

## Purpose
Configures generated pass declarations, C API registration includes, and documentation for the Async dialect passes.

## Important APIs/Data Structures
The CMake entries generate `Passes.h.inc`, `Passes.capi.h.inc`, `Passes.capi.cpp.inc`, register `MLIRAsyncPassIncGen`, and emit `AsyncPasses` documentation.

## Control Flow
During the build, TableGen reads `Passes.td`, emits pass declaration and registration fragments, and makes them available to `Passes.h` and C API users.

## Dependencies
It depends on MLIR pass TableGen CMake helpers and the async pass definition file in the same directory.

## Integration Points
Generated pass declarations are consumed by the Async transform library and command-line MLIR tools.

## Risks
The `-name Async` and C API prefix must remain synchronized with generated include consumers. Missing C API fragments break downstream C API builds.

## Test/Build Signals
Successful `MLIRAsyncPassIncGen`, generated pass docs, and compilation of async pass registration are the primary signals.
