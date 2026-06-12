# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/hir/type_ref.rs

## Purpose

`type_ref.rs` defines unresolved HIR references to types, lifetimes, trait bounds, fn pointer types, const references, and mutability/rawness qualifiers. These structures are created from syntax before name resolution and type inference.

## Important APIs and Data Structures

- Qualifiers: `Mutability` and `Rawness` with helper constructors and query/display keywords.
- IDs and wrappers: `TypeRefId`, `LifetimeRefId`, and `PathId`, where `PathId` guarantees a `TypeRef::Path` by convention.
- Type structures: `TraitRef`, `FnType`, `ArrayType`, `RefType`, and the main `TypeRef` enum.
- Lifetime and bound structures: `LifetimeRef`, `TypeBound`, `UseArgRef`, and `TraitBoundModifier`.
- `ConstRef` stores an expression ID for const generic/count contexts.

## Control Flow

The file is mostly structural. Helper methods convert booleans into `Mutability`/`Rawness`, expose reference/raw-pointer keywords, split `FnType` parameters from its return type, construct the unit type as an empty tuple, and project path-like bounds through `TypeBound::as_path`.

## Dependencies

It depends on `hir_expand::Name`, `la_arena::Idx`, `rustc_abi::ExternAbi`, `thin_vec`, expression-store `Path`/`ExpressionStore`, HIR expression IDs, and global `TypeParamId`/`LifetimeParamId` wrappers.

## Integration Points

Signature and body lowering allocate `TypeRef` and `LifetimeRef` values in expression stores. `pretty.rs` prints these structures, `generics.rs` stores defaults and predicates using their IDs, and later semantic layers resolve `Path`, `TypeParam`, `LifetimeRef::Param`, and `ConstRef` entries.

## Risks

`PathId::from_type_ref_unchecked` relies on callers maintaining the path invariant. `FnType::split_params_and_ret` expects the last element to be the return type and will panic if lowering produces an empty parameter list. Memory layout assertions constrain future enum growth on 64-bit targets. `TypeBound::Use` and `TraitBoundModifier::Maybe` must be preserved for newer Rust bound syntax.

## Test/Build Signals

Signals include successful signature/body lowering tests for references, raw pointers, arrays, fn pointers, impl/dyn traits, higher-ranked bounds, use bounds, const generics, and placeholders. Build signals include target-specific size assertions and exhaustive printing in `pretty.rs`.
