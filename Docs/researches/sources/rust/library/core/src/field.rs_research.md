# Research: sources/rust/library/core/src/field.rs

## Purpose

This file defines unstable field reflection building blocks. It provides a compiler-recognized zero-sized type that represents a specific field, a `field_of!` macro that expands to that type, and an unsafe `Field` trait whose implementations are supplied by the compiler when field layout guarantees are known.

## Important APIs and Data Structures

- `FieldRepresentingType<T, const VARIANT: u32, const FIELD: u32>` is a fundamental lang item representing a field of a base type `T`, with variant and field indices encoded as const generics.
- The private `_phantom: PhantomData<fn(T) -> T>` makes the type invariant over `T`.
- Trait implementations include `Debug`, `Copy`, `Clone`, `Default`, `Hash`, `PartialEq`, `Eq`, `PartialOrd`, and `Ord`.
- `field_of!($Container, $fields)` is an unstable macro that delegates to builtin compiler syntax.
- `unsafe trait Field` exposes associated `Base`, associated `Type`, and `const OFFSET` computed by `crate::intrinsics::field_offset::<Self>()`.

## Control Flow

The only meaningful runtime control flow is in the `Debug` implementation. It uses const type reflection through `crate::mem::type_info::{Type, TypeKind}` to distinguish structs, tuples, enums, and unions, then prints a `field_of!(...)` expression using either field names or tuple indices. Other trait implementations are simple zero-sized marker behavior routed through `PhantomData`.

`field_of!` itself has no ordinary Rust expansion in this file; it invokes a compiler builtin. The `Field` trait's `OFFSET` default likewise relies on a compiler intrinsic.

## Dependencies

The file depends on `crate::fmt`, `crate::hash::{Hash, Hasher}`, `crate::marker::PhantomData`, `crate::mem::type_info`, `crate::any::type_name`, and `crate::intrinsics::field_offset`. It also depends heavily on compiler lang item handling and trait solver support.

## Integration Points

The comments explicitly tie `Field` candidate generation to old and new trait solvers: `assemble_candidates_for_field_trait` in `rustc_trait_selection` and `consider_builtin_field_candidate` in `rustc_next_trait_solver`. The macro uses `builtin # field_of`, and the trait is marked `#[rustc_deny_explicit_impl]`, so ordinary user code cannot implement the safety contract manually.

## Risks

This is unstable and compiler-coupled. Any change to `Field` bounds, associated items, or trait impl completeness must be mirrored in compiler trait solving and macro expansion. Because `FieldRepresentingType` is `#[fundamental]`, stabilizing or adding trait impls later can have coherence consequences. The `Debug` implementation assumes type reflection data has the expected shape and field indices are valid for the represented type.

## Test and Build Signals

Build signals include successful compiler recognition of the `field_representing_type`, `field`, `field_base`, `field_type`, and `field_offset` lang items. Tests should cover macro expansion for structs, tuple structs/tuples, unions, and enum variants, plus trait solver-provided `Field` associated types and offsets. Formatting tests can validate the debug output shape.
