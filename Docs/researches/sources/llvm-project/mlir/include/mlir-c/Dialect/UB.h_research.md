# Research: sources/llvm-project/mlir/include/mlir-c/Dialect/UB.h

## Purpose
This header declares the C API dialect registration hook for the MLIR UB dialect.

## Important APIs/Data Structures
- `MLIR_DECLARE_CAPI_DIALECT_REGISTRATION(UB, ub)` declares the UB dialect handle getter.
- It uses `MlirDialectHandle` and context registration/loading APIs from `mlir-c/IR.h`.

## Control Flow
No control flow is implemented. Runtime behavior is the standard C dialect-handle sequence: get handle, insert/register/load through an MLIR context or registry.

## Dependencies
The only direct dependency is `mlir-c/IR.h`.

## Integration Points
The header allows C clients and plugin-style loaders to make UB dialect operations/types available in an `MlirContext`.

## Risks
The declaration requires a matching exported implementation at link time. Consumers must register or load the dialect before parsing UB dialect syntax.

## Test/Build Signals
Build tests should include the header and link the UB CAPI symbol. Runtime tests should verify the UB dialect handle can be loaded in an `MlirContext`.
