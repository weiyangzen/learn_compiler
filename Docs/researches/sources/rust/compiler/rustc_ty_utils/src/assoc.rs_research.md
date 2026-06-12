# Research: sources/rust/compiler/rustc_ty_utils/src/assoc.rs

## Purpose
This file provides associated item queries for traits and impls, including synthetic associated types for return-position `impl Trait` in traits and trait impls.

## Important APIs/Data Structures
Providers include `associated_item_def_ids`, `associated_items`, `associated_item`, `impl_item_implementor_ids`, and `associated_types_for_impl_traits_in_trait_or_impl`. `RPITVisitor` finds opaque return types. Synthetic associated types use `ImplTraitInTraitData`.

## Control Flow
Trait and impl associated item id queries collect declared items and append synthetic RPITIT associated items. `associated_item` lowers HIR trait or impl items into `ty::AssocItem` with kind and container metadata. For traits, RPIT visitor creates anonymous associated types under the trait. For impls, the code maps trait synthetic associated types to impl-side synthetic associated types and adjusts generics under the impl parent.

## Dependencies
The file depends on HIR item structures, definition creation APIs, def-path disambiguators, `TyCtxt`, `DefKind`, `AssocItem`, `AssocContainer`, and opaque type origin metadata.

## Integration Points
Trait selection, type checking, vtable construction, diagnostics, and rustdoc all query associated item metadata. RPITIT lowering relies on these synthetic associated types to represent `impl Trait` returns in trait methods.

## Risks
Synthetic def creation must preserve spans, visibility, defaultness, and generics well enough for type checking and diagnostics. Incorrect trait-to-impl mapping can break RPITIT normalization or associated item lookup. Trait aliases intentionally produce empty associated item sets.

## Test/Build Signals
Signals include tests for associated items, RPITIT in traits and impls, async trait-like lowering, impl item matching, and diagnostics around anonymous associated types.
