# Research: sources/rust/library/core/src/mem/type_info.rs

## Purpose

This unstable module exposes an MVP for compile-time type information that can be processed at runtime or during const evaluation.

## Important APIs/Data Structures

- `Type` is the `type_info` lang item and contains `kind: TypeKind`.
- `TraitImpl<T: PointeeSized>` stores a raw `DynMetadata<T>` vtable and exposes `get_vtable`.
- `TypeId::info(self) -> Type` calls the `type_of` intrinsic; `Type::of<T: ?Sized>()` computes a type's information from `type_id::<T>()`.
- `TypeKind` variants cover tuples, arrays, slices, dyn traits, structs, enums, unions, primitives, `str`, references, pointers, function pointers, and `Other`.
- Data structs describe `Tuple`, `Field`, `Array`, `Slice`, `DynTrait`, `DynTraitPredicate`, `Trait`, `Struct`, `Union`, `Enum`, `Variant`, generics, primitives, references, pointers, and function pointers.
- `FnPtr` records unsafety, ABI, input `TypeId`s, output `TypeId`, and variadic status.
- `Abi` records named ABI strings, Rust ABI, and C ABI.
- `TypeId::size(self) -> Option<usize>` calls `intrinsics::size_of_type_id`.

## Control Flow

The module mostly defines data carriers. The active paths are intrinsic calls: `TypeId::info` delegates to `type_of`, `Type::of` obtains a `TypeId` and calls `info`, and `TypeId::size` asks the compiler for the represented type size. `TraitImpl::get_vtable` returns stored metadata by value.

## Dependencies

The file depends on `any::TypeId`, intrinsics `type_id`, `type_of`, and `size_of_type_id`, `PointeeSized`, and `ptr::DynMetadata`. It is compiled as `core::mem::type_info` and gated by `type_info`.

## Integration Points

`mem/mod.rs` exposes this module. Rustc must synthesize the `Type`, `TypeKind`, `Field`, and related data through the `type_of` intrinsic. Consumers can use `TypeId`-based reflection to inspect generic instantiations, fields, variants, pointer mutability, primitive widths, and function pointer ABIs.

## Risks

The module warns that `Type::of` can expose `TypeId`s not necessarily derived from `'static` types, which may break assumptions in crates that treat `TypeId` as `'static`-only. All structs/enums are `non_exhaustive` because the MVP is incomplete. Field offsets and layout metadata must match rustc exactly and may be target-dependent. Vtable metadata exposure is low-level and must preserve trait object invariants.

## Test/Build Signals

Signals include const-eval tests for `Type::of`, `TypeId::info`, and `TypeId::size`, compiler tests for each `TypeKind`, layout/offset tests for structs/enums/unions, dyn trait/vtable tests, ABI/function pointer tests, and feature-gate tests for `type_info`.
