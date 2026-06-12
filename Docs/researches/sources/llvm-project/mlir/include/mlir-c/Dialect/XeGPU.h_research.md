# Research: sources/llvm-project/mlir/include/mlir-c/Dialect/XeGPU.h

## Purpose
This header declares the C API registration hook for the XeGPU dialect.

## Important APIs/Data Structures
- `MLIR_DECLARE_CAPI_DIALECT_REGISTRATION(XeGPU, xegpu)` declares the XeGPU dialect handle getter.
- It depends on the standard dialect-handle type and context APIs from `IR.h`.

## Control Flow
The file has no executable logic. Clients use the emitted handle with the generic MLIR C dialect registration and loading functions.

## Dependencies
It includes `mlir-c/IR.h`.

## Integration Points
It makes XeGPU dialect registration available to C clients, foreign-language bindings, and plugin-style dialect loaders.

## Risks
The declaration requires a matching implementation in the linked MLIR build. Dialect loading is still mandatory before parsing or constructing XeGPU IR.

## Test/Build Signals
Signals include header compilation, exported handle linkage, and a dialect load smoke test against an `MlirContext`.
