# Research: sources/llvm-project/mlir/examples/standalone/lib/CAPI/Dialects.cpp

## Purpose
Implements the standalone dialect C API declared in `Standalone-c/Dialects.h`.

## Important APIs/Data Structures
`MLIR_DEFINE_CAPI_DIALECT_REGISTRATION`, `mlirStandaloneCustomTypeGet`, `mlirStandaloneTypeIsACustomType`, and `mlirStandaloneCustomTypeGetTypeID`.

## Control Flow
Dialect registration macro binds the C handle to `mlir::standalone::StandaloneDialect`. Type functions unwrap C API handles, call generated C++ `CustomType` APIs, test with `llvm::isa`, and wrap results back into C API types.

## Dependencies
Depends on standalone dialect/type headers and `mlir/CAPI/Registration.h` wrapping utilities.

## Integration Points
Used by the C API test and nanobind extension to expose dialect and custom type functionality outside C++.

## Risks
Requires the dialect type definitions to be registered in the target context. C/C++ wrapper type mismatches would be ABI-visible.

## Test/Build Signals
C test can register the dialect, build `!standalone.custom`, and verify type identity.
