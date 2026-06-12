# Research: sources/llvm-project/mlir/include/mlir/CAPI/Utils.h

## Purpose
C API General Utilities. It bridges opaque MLIR C API handles to the underlying C++ IR, pass, diagnostic, execution-engine, or support types.

## Important APIs/Data Structures
- Includes: `utility`, `mlir-c/Support.h`, `llvm/Support/raw_ostream.h`.
- Classes/structs: `CallbackOstream`.
- Enums and typedef-style aliases: none declared directly.
- Functions and generated declarations: `opaqueData`, `write_impl`, `callback`, `MLIR_CAPI_UTILS_H`.

## Control Flow
There is almost no executable control flow in the header. Callers include it from C API implementations, then macro-generated wrap/unwrap helpers or declared bridge functions translate between opaque C structs and C++ objects such as `CallbackOstream`.

## Dependencies
It depends on headers `utility`, `mlir-c/Support.h`, `llvm/Support/raw_ostream.h`; namespace use centers on `mlir`, `detail`.

## Integration Points
Integrated by C API implementation files and public `mlir-c/*` headers; the wrap/unwrap layer is the boundary between stable C handles and internal C++ classes.

## Risks
- opaque C handle wrapping is type-sensitive and can hide lifetime or ownership mistakes

## Test/Build Signals
- header guard `MLIR_CAPI_UTILS_H` protects repeated inclusion
- C API compile/link tests should verify wrapper type consistency
