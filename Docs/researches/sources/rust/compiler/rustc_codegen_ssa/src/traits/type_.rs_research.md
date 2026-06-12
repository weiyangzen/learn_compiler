# Research: sources/rust/compiler/rustc_codegen_ssa/src/traits/type_.rs

## Purpose
This file defines backend hooks for constructing, querying, and deriving backend types from Rust layouts and ABI descriptions.

## Important APIs/data structures
`BaseTypeCodegenMethods` covers primitive/backend type constructors and type inspection. `DerivedTypeCodegenMethods` derives function, immediate, scalar-pair, cast, and array/vector/pointer types. `LayoutTypeCodegenMethods` maps `TyAndLayout` to backend memory/immediate types. `TypeMembershipCodegenMethods` classifies backend representation forms. `ArgAbiBuilderMethods` handles ABI argument extension/casting. `TypeCodegenMethods` is a compound alias.

## Control flow
Shared codegen asks the backend context for primitive and layout-derived types, then uses membership queries to choose immediate versus memory paths. ABI helpers apply per-argument extension or cast transformations during call lowering. Default implementations can build derived types from primitive hooks and layout metadata.

## Dependencies
Dependencies include `rustc_abi` primitives, address spaces, integers/floats/registers, `Ty`, `TyAndLayout`, `FnAbi`, `ArgAbi`, `CastTarget`, `TypeKind`, backend types, and place representation.

## Integration points
`rvalue.rs`, `place.rs`, constants, calls, and builder defaults all depend on type construction and classification. Backend implementations define how Rust ABI/layout concepts map to LLVM/GCC/native IR type systems.

## Risks
Mismatches between layout classification and actual backend type construction can cause invalid loads, stores, calls, or transmutes. Scalar pairs, SIMD/scalable vectors, and pointer address spaces are particularly sensitive. ABI argument transformations must match target calling convention.

## Test/build signals
Signals include ABI/codegen tests for scalar pairs, aggregates, SIMD vectors, scalable vectors, pointer address spaces, function signatures, layout-derived immediate types, and cross-backend compile tests.
