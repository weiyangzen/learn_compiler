# Research: sources/llvm-project/mlir/include/mlir-c/BuiltinTypes.h

## Purpose
This header declares the C API for MLIR builtin types.

## Important APIs/Data Structures
It covers integer, index, numerous floating-point formats, none, complex, shaped-type queries, vector and scalable-vector construction, ranked and unranked tensor types, ranked and unranked memref types, tuple types, function types, opaque types, and helpers for dynamic sizes/strides/offsets. It exposes type IDs, mnemonic names, predicates, constructors, checked constructors, and structural accessors.

## Control Flow
Clients create context-owned type objects, classify them, inspect element/rank/shape/memory-space/function-signature structure, and use checked constructors to diagnose invalid vector/tensor/memref shapes. The header has no implementation control flow beyond declared API contracts.

## Dependencies
Dependencies are `mlir-c/AffineMap.h`, `mlir-c/IR.h`, and `<stdint.h>`.

## Integration Points
It integrates with operation builders, attribute APIs, dialect C APIs, Python interop, and any C user constructing or verifying MLIR IR. Affine maps are used for memref layout support.

## Risks
Risks include invalid shape arrays, misuse of dynamic size sentinel values, subtype accessor calls on non-matching types, and differences between ranked/unranked shaped types. Scalable-vector flags must match rank exactly.

## Test/Build Signals
Build signals are exported declarations and header guard coverage. Tests should exercise constructors, checked failure paths, type ID/name queries, shaped-type introspection, and function/memref/vector round trips.
