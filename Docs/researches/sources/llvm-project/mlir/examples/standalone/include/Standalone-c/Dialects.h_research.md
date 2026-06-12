# Research: sources/llvm-project/mlir/examples/standalone/include/Standalone-c/Dialects.h

## Purpose
Declares the C API surface for registering the standalone dialect and constructing/querying its custom type.

## Important APIs/Data Structures
`MLIR_DECLARE_CAPI_DIALECT_REGISTRATION(Standalone, standalone)`, `mlirStandaloneCustomTypeGet`, `mlirStandaloneTypeIsACustomType`, and `mlirStandaloneCustomTypeGetTypeID`.

## Control Flow
The header exposes C-callable declarations inside `extern "C"` when included from C++, with MLIR C API types used for contexts, strings, types, and type IDs.

## Dependencies
Depends on `mlir-c/IR.h` and the C API export macros/types provided by MLIR.

## Integration Points
Implemented by `lib/CAPI/Dialects.cpp`, consumed by C tests and the nanobind Python extension.

## Risks
The C API must remain ABI-compatible with the implementation and generated dialect registration name. Type construction assumes the dialect/type is registered in the context.

## Test/Build Signals
Build signal is successful inclusion from C and C++. Runtime signal is the C API test constructing and identifying `!standalone.custom`.
