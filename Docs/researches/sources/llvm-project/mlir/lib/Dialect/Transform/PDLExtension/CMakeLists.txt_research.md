# Research: sources/llvm-project/mlir/lib/Dialect/Transform/PDLExtension/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRTransformPDLExtension` library, which connects Transform dialect operations with PDL matching.

## Important APIs/data structures
- `add_mlir_dialect_library(MLIRTransformPDLExtension ...)` declares the library.
- Source files are `PDLExtension.cpp` and `PDLExtensionOps.cpp`.
- Generated dependency is `MLIRTransformDialectPDLExtensionOpsIncGen`.
- Public link dependencies are `MLIRIR`, `MLIRTransformDialect`, `MLIRPDLDialect`, and `MLIRPDLInterpDialect`.

## Control flow
CMake declares sources, orders generated op definitions before compilation, and exports PDL/PDLInterp/Transform dependencies to consumers.

## Dependencies
The target depends on MLIR IR, core Transform dialect support, the PDL dialect, and the PDL interpreter dialect used when compiling pattern modules.

## Integration points
Tools link this library and register the PDL extension to parse and run PDL-backed transform matching operations.

## Risks
- Missing PDLInterp linkage would break pattern compilation/application paths even if parsing succeeds.
- ODS-generated op dependency names must remain aligned with the PDL extension definitions.

## Test/build signals
Successful build of `MLIRTransformPDLExtension` and transform tests that use `WithPDLPatternsOp` and `PDLMatchOp` are the main signals.
