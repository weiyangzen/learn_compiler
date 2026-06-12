# Research: sources/rust/compiler/rustc_lint/src/deref_into_dyn_supertrait.rs

## Purpose

`deref_into_dyn_supertrait.rs` detects `Deref` implementations where `Self` is a `dyn SubTrait` object and `Target` is a `dyn SuperTrait` object. Such impls are shadowed by trait upcasting coercions, so implicit deref behavior can change.

## Important APIs/Data Structures

The lint is `DEREF_INTO_DYN_SUPERTRAIT`, implemented by `DerefIntoDynSupertrait`. The pass uses `LateContext::get_associated_type` to resolve `<Self as Deref>::Target`, `rustc_trait_selection::traits::supertraits` to enumerate supertraits, and typed diagnostics `SupertraitAsDerefTarget` and `SupertraitAsDerefTargetLabel`.

## Control Flow

`check_item` filters to impl items for the `Deref` lang item. It resolves the impl self type and requires it to be a dynamic trait object with a principal trait. It resolves the associated `Target` type and requires that to also be a dynamic trait object. It then checks whether the target principal is among the supertraits of the self principal. On a match, it erases regions for presentation, optionally finds the associated `Target` item span, and emits the lint on the impl.

## Dependencies

The pass depends on HIR impl representation, `LangItem::Deref`, type query APIs, existential trait references, region erasure, and supertrait traversal from trait selection.

## Integration Points

This lint integrates with trait upcasting behavior and the `Deref` lang item. It relies on associated item lookup to attach secondary labels to `type Target = ...` when available.

## Risks

The logic only considers dynamic trait objects with principal traits and associated `Target` resolvable by the current typing environment. Changes to trait upcasting priority, dyn trait representation, or associated type normalization could affect when the lint fires.

## Test/Build Signals

Tests should cover direct supertrait targets, unrelated dyn targets, non-dyn self types, explicit deref calls, region-heavy object types, and impls where the `Target` associated type span is present or absent.
