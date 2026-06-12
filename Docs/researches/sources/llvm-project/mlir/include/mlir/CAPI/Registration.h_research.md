# Research: sources/llvm-project/mlir/include/mlir/CAPI/Registration.h

## Purpose
C API Registration implementation. It bridges opaque MLIR C API handles to the underlying C++ IR, pass, diagnostic, execution-engine, or support types.

## Important APIs/Data Structures
- Includes: `mlir-c/IR.h`, `mlir/CAPI/IR.h`, `mlir/CAPI/Support.h`.
- Classes/structs: `MlirDialectRegistrationHooks`.
- Enums and typedef-style aliases: `void`, `MlirDialect`, `MlirStringRef`, `struct`.
- Functions and generated declarations: `MlirDialect`, `MlirStringRef`, `Dialect`, `DialectGetNamespace`, `wrap`, `__`, `MLIR_CAPI_REGISTRATION_H`, `MLIR_DEFINE_CAPI_DIALECT_REGISTRATION`.

## Control Flow
There is almost no executable control flow in the header. Callers include it from C API implementations, then macro-generated wrap/unwrap helpers or declared bridge functions translate between opaque C structs and C++ objects such as `MlirDialectRegistrationHooks`.

## Dependencies
It depends on headers `mlir-c/IR.h`, `mlir/CAPI/IR.h`, `mlir/CAPI/Support.h`; namespace use centers on none declared directly.

## Integration Points
Integrated by C API implementation files and public `mlir-c/*` headers; the wrap/unwrap layer is the boundary between stable C handles and internal C++ classes.

## Risks
- opaque C handle wrapping is type-sensitive and can hide lifetime or ownership mistakes

## Test/Build Signals
- header guard `MLIR_CAPI_REGISTRATION_H` protects repeated inclusion
- C API compile/link tests should verify wrapper type consistency
