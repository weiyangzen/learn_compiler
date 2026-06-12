# Research: sources/rust/compiler/rustc_abi/src/layout/ty.rs

## Purpose
`layout/ty.rs` provides nightly-only wrappers that connect raw `LayoutData` to compiler type representations. It exposes an interned `Layout` and a `TyAndLayout` pair with traversal helpers for fields, variants, pointee metadata, transparent wrappers, and ABI classification.

## Important APIs/Data Structures
The key types are `Layout<'a>`, `TyAndLayout<'a, Ty>`, and the trait `TyAbiInterface<'a, C>`. The trait defines callbacks for variant layout lookup, field layout lookup, pointee info lookup, type-category predicates, scalable vector detection, and the pass-indirect flag.

## Control Flow
`Layout` dereferences to interned `LayoutData` and exposes accessors for fields, variants, backend representation, largest niche, alignment, size, maximum repr alignment, and unadjusted ABI alignment. `TyAndLayout` delegates field and variant traversal to `TyAbiInterface`. Helper methods recursively inspect one-field memory wrappers for single floating-point or vector elements, peel transparent wrappers through their only non-1-ZST field, and decide whether non-Rustic ABIs should pass the type indirectly.

## Dependencies
This file depends on `rustc_data_structures::intern::Interned`, `rustc_macros::StableHash`, `FieldIdx`, `VariantIdx`, and ABI primitives including `BackendRepr`, `FieldsShape`, `PointeeInfo`, `Primitive`, `Float`, `Size`, and `Variants`.

## Integration Points
The module is re-exported from `layout.rs` under the `nightly` feature. It is the bridge between `rustc_abi`'s generic layout engine and rustc's higher-level type system, while keeping the core crate usable without nightly-only type machinery.

## Risks
Trait implementations must preserve exact type/layout correspondence for synthetic layouts such as enum variants and wide pointers. Transparent wrapper peeling depends on `non_1zst_field`; incorrect 1-ZST detection can affect ABI passing. The pass-indirect behavior is ABI-visible for non-Rust conventions.

## Test/Build Signals
Compilation requires the `nightly` feature. Signals include ABI tests for transparent wrappers, single FP/vector element classification, pointee metadata, and `#[rustc_pass_indirectly_in_non_rustic_abis]` behavior.
