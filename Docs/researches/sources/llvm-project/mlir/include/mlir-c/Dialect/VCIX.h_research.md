# Research: sources/llvm-project/mlir/include/mlir-c/Dialect/VCIX.h

## Purpose
This header exposes C API registration for the VCIX dialect.

## Important APIs/Data Structures
- `MLIR_DECLARE_CAPI_DIALECT_REGISTRATION(VCIX, vcix)` declares the dialect-handle getter.
- The handle is used by generic dialect registry and context APIs from `IR.h`.

## Control Flow
The header has no executable control flow. Clients use the emitted handle with `mlirDialectHandleInsertDialect`, `mlirDialectHandleRegisterDialect`, or `mlirDialectHandleLoadDialect`.

## Dependencies
It includes only `mlir-c/IR.h`.

## Integration Points
It is the C-facing entry point for VCIX dialect registration and loading.

## Risks
VCIX availability depends on building and linking the dialect CAPI implementation. Loading the handle is still required before VCIX operations are recognized by a context.

## Test/Build Signals
Signals include successful header inclusion from C, exported `mlirGetDialectHandle__vcix__`, and runtime context loading checks.
