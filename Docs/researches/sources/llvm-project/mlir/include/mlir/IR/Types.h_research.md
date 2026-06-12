# Research: sources/llvm-project/mlir/include/mlir/IR/Types.h

## Purpose
Defines the public `mlir::Type` value wrapper, type traits/interfaces, LLVM integration hooks, and the conventions concrete MLIR type classes must follow.

## Important APIs and Data Structures
`Type` wraps a `TypeStorage *` owned by `MLIRContext` and exposes TypeID, context, dialect, builtin numeric predicates, printing, trait/interface queries, immediate sub-element walking/replacement, recursive walking/replacement, and opaque pointer conversion. `Type::TypeBase` is the base template for concrete types. `TypeTrait::TraitBase`, `TypeInterface`, `TypeTrait::IsMutable`, `DenseMapInfo`, `PointerLikeTypeTraits`, and `CastInfo` support extension and LLVM-style use.

## Control Flow
Concrete types are uniqued through `detail::TypeUniquer` from `TypeSupport.h`. Runtime casts compare dynamic TypeIDs from storage. Sub-element APIs dispatch through `AbstractType` callbacks registered by the dialect.

## Dependencies
Depends on `TypeSupport.h`, LLVM array refs, dense map support, and pointer-like traits. It also relies on attribute/type walker and replacer utilities made available through the MLIR IR support stack.

## Integration Points
Every MLIR type class derives from or interoperates with this wrapper. Dialect definitions, builders, verifiers, parsers, printers, and data layout queries all use `Type` as the stable by-value handle.

## Risks
`Type` methods assume a non-null implementation unless checking boolean state first. `setType`-style mutation exists on values, not types; type storage identity is immutable except explicit mutable components. Cast behavior depends on correct TypeID registration.

## Test and Build Signals
Tests should cover uniquing identity, null handling, builtin predicates, interface promises, trait queries, sub-element walk/replace, hashing, pointer-like storage, and LLVM-style `isa`/`cast` across type hierarchies.
