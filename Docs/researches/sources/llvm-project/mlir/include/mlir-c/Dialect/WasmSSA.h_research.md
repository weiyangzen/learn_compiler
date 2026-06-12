# Research: sources/llvm-project/mlir/include/mlir-c/Dialect/WasmSSA.h

## Purpose
This header declares the C API registration entry for the WasmSSA dialect.

## Important APIs/Data Structures
- `MLIR_DECLARE_CAPI_DIALECT_REGISTRATION(WasmSSA, wasmssa)` emits the WasmSSA dialect-handle declaration.
- It uses the generic `MlirDialectHandle` workflow from `mlir-c/IR.h`.

## Control Flow
There is no control flow in the header. Runtime use is limited to obtaining and applying the dialect handle to a registry or context.

## Dependencies
The direct dependency is `mlir-c/IR.h`.

## Integration Points
This header enables C clients to load WasmSSA dialect definitions into an MLIR context.

## Risks
Consumers need a linked implementation for the declared handle and must load the dialect before parsing WasmSSA IR.

## Test/Build Signals
Relevant signals are successful C compilation, exported handle linkage, and a context-loading smoke test.
