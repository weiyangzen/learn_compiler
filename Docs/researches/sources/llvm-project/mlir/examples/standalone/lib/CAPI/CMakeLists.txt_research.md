# Research: sources/llvm-project/mlir/examples/standalone/lib/CAPI/CMakeLists.txt

## Purpose
Builds the standalone dialect public C API library.

## Important APIs/Data Structures
Target `StandaloneCAPI` via `add_mlir_public_c_api_library`, source `Dialects.cpp`, dependency `MLIRStandalone`, and linked libraries `MLIRCAPIIR` and `MLIRStandalone`.

## Control Flow
The file declares a C API library that participates in MLIR C API aggregation and links it against the core standalone dialect implementation.

## Dependencies
Depends on `AddMLIR.cmake` C API helper and the standalone dialect library target.

## Integration Points
Integrated from `lib/CMakeLists.txt`; consumed by C tests and Python common C API aggregation.

## Risks
The C API target must be built with the right visibility/export definitions from `add_mlir_public_c_api_library`.

## Test/Build Signals
Signals are a built `StandaloneCAPI` target and exported C symbols for dialect/type functions.
