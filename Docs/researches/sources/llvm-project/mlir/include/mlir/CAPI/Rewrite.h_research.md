# Research: sources/llvm-project/mlir/include/mlir/CAPI/Rewrite.h

## Purpose
C API Utils for Core MLIR classes. It bridges opaque MLIR C API handles to the underlying C++ IR, pass, diagnostic, execution-engine, or support types.

## Important APIs/Data Structures
- Includes: `mlir-c/Rewrite.h`, `mlir/CAPI/Wrap.h`, `mlir/IR/PatternMatch.h`, `mlir/Rewrite/FrozenRewritePatternSet.h`, `mlir/Transforms/DialectConversion.h`.
- Classes/structs: none declared directly.
- Enums and typedef-style aliases: none declared directly.
- Functions and generated declarations: `MLIR_CAPI_REWRITE_H`, `DEFINE_C_API_PTR_METHODS`.

## Control Flow
There is almost no executable control flow in the header. Callers include it from C API implementations, then macro-generated wrap/unwrap helpers or declared bridge functions translate between opaque C structs and C++ objects such as none declared directly.

## Dependencies
It depends on headers `mlir-c/Rewrite.h`, `mlir/CAPI/Wrap.h`, `mlir/IR/PatternMatch.h`, `mlir/Rewrite/FrozenRewritePatternSet.h`, `mlir/Transforms/DialectConversion.h`; namespace use centers on none declared directly.

## Integration Points
Integrated by C API implementation files and public `mlir-c/*` headers; the wrap/unwrap layer is the boundary between stable C handles and internal C++ classes.

## Risks
- opaque C handle wrapping is type-sensitive and can hide lifetime or ownership mistakes
- conversion helper signatures affect many rewrite patterns and legalization paths

## Test/Build Signals
- header guard `MLIR_CAPI_REWRITE_H` protects repeated inclusion
- C API compile/link tests should verify wrapper type consistency
