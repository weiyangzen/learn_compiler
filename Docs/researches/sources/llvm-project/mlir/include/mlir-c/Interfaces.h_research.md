# Research: sources/llvm-project/mlir/include/mlir-c/Interfaces.h

## Purpose
This header exposes selected MLIR operation interfaces to the C API: generic interface checks, type inference, shaped type inference, conditional speculatability, and memory effects.

## Important APIs/Data Structures
- `mlirOperationImplementsInterface` and `mlirOperationImplementsInterfaceStatic` query interface support by `MlirTypeID`.
- `MlirTypesCallback` and `MlirShapedTypeComponentsCallback` return inferred type information.
- `MlirSpeculatability` models non-speculatable, speculatable, and recursively speculatable operations.
- Callback structs attach fallback models for `ConditionallySpeculatable` and `MemoryEffectsOpInterface`.
- `MlirMemoryEffectInstancesList` is an opaque list filled by memory-effect callbacks.

## Control Flow
Clients query interface type IDs, test operations or operation names for support, call inference APIs, or attach context-specific fallback models that later route interface calls to C callbacks.

## Dependencies
It depends on `mlir-c/IR.h` and `mlir-c/Support.h`.

## Integration Points
The header integrates C clients with MLIR verification, builders, transforms, canonicalization, and analysis code that relies on operation interfaces.

## Risks
Static interface attachment is context-sensitive. Inference APIs require attributes, properties, operands, and regions that match the target operation builder contract. Callback `userData` lifetime must match construct/destruct hooks.

## Test/Build Signals
Tests should cover interface detection, return type inference for registered ops, shaped component callbacks, fallback speculatability models, and memory effect model attachment.
