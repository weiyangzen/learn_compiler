# Research: sources/llvm-project/mlir/include/mlir/Support/TypeID.h

## Purpose
This header implements MLIR's RTTI-independent type identity mechanism.

## Important APIs/Data Structures
`TypeID` wraps an opaque aligned storage pointer, supports equality, hashing, and pointer-like conversions, and exposes `TypeID::get<T>()`. Resolver infrastructure supports fallback type-name registration, inline `resolveTypeID`, self-owning explicit ids, fallback explicit ids, and internal inline ids. Macros such as `MLIR_DECLARE_EXPLICIT_TYPE_ID`, `MLIR_DEFINE_EXPLICIT_TYPE_ID`, and `MLIR_DEFINE_EXPLICIT_INTERNAL_INLINE_TYPE_ID` declare common patterns.

## Control Flow
When code requests `TypeID::get<T>()`, the resolver either calls a type-provided `resolveTypeID`, returns an explicit specialization, or registers an implicit name-based id. The resulting storage pointer is stable and can key interface maps, storage uniquers, and dyn-cast style hierarchies.

## Dependencies
It depends on `LLVM.h`, DenseMap info, hashing, STL extras, allocators, compiler attributes, pointer-like traits, and type-name support.

## Integration Points
`TypeID` is used by interfaces, `StateStack`, storage uniquing, pass and dialect infrastructure, and any MLIR class hierarchy needing non-RTTI identification.

## Risks
Fallback name-based ids are slower and cannot safely identify anonymous-namespace types. Explicit ids must have exactly one strong definition across shared-library boundaries unless fallback behavior is intended. Forward-declared types cannot use fallback resolution.

## Test/Build Signals
Tests should compare ids for distinct and identical types, exercise explicit and internal inline macros, use ids in DenseMap and pointer-like utilities, and cover shared-library or fallback configurations where available.
