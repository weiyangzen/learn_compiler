# Research: sources/llvm-project/mlir/include/mlir/CAPI/Wrap.h

## Purpose
C API Utilities. It bridges opaque MLIR C API handles to the underlying C++ IR, pass, diagnostic, execution-engine, or support types.

## Important APIs/Data Structures
- Includes: `mlir-c/IR.h`, `mlir/Support/LLVM.h`.
- Classes/structs: none declared directly.
- Enums and typedef-style aliases: none declared directly.
- Functions and generated declarations: `unwrap`, `wrap`, `MLIR_CAPI_WRAP_H`, `DEFINE_C_API_PTR_METHODS`, `DEFINE_C_API_METHODS`.

## Control Flow
There is almost no executable control flow in the header. Callers include it from C API implementations, then macro-generated wrap/unwrap helpers or declared bridge functions translate between opaque C structs and C++ objects such as none declared directly.

## Dependencies
It depends on headers `mlir-c/IR.h`, `mlir/Support/LLVM.h`; namespace use centers on none declared directly.

## Integration Points
Integrated by C API implementation files and public `mlir-c/*` headers; the wrap/unwrap layer is the boundary between stable C handles and internal C++ classes.

## Risks
- opaque C handle wrapping is type-sensitive and can hide lifetime or ownership mistakes

## Test/Build Signals
- header guard `MLIR_CAPI_WRAP_H` protects repeated inclusion
- C API compile/link tests should verify wrapper type consistency
