# Research: sources/llvm-project/mlir/include/mlir-c/Dialect/XeVM.h

## Purpose
This header exposes C API registration for the XeVM dialect.

## Important APIs/Data Structures
- `MLIR_DECLARE_CAPI_DIALECT_REGISTRATION(XeVM, xevm)` declares the dialect-handle getter.
- The header uses the common `MlirDialectHandle` mechanism from `mlir-c/IR.h`.

## Control Flow
There is no logic in the header. The runtime flow is handle lookup followed by registry insertion, dialect registration, or dialect loading.

## Dependencies
The direct include is `mlir-c/IR.h`.

## Integration Points
It provides the C registration surface for tools that need XeVM dialect support.

## Risks
The include guard uses `MLIR_C_DIALECT_XeVM_H`, with mixed casing; it is harmless but slightly inconsistent with nearby headers. Linkage still depends on a built XeVM CAPI implementation.

## Test/Build Signals
Tests should compile the header, link the exported `xevm` handle getter, and verify successful context loading.
