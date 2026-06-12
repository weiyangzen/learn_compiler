# Research: sources/rust/compiler/rustc_lint/src/multiple_supertrait_upcastable.rs

## Purpose

This file implements the feature-gated `multiple_supertrait_upcastable` late lint. It detects dyn-compatible traits that directly list more than one relevant supertrait, because supporting upcasts through multiple supertraits may require extra vtable storage.

## Important APIs and Data Structures

The lint is `MULTIPLE_SUPERTRAIT_UPCASTABLE`, implemented by `MultipleSupertraitUpcastable`. It inspects `hir::ItemKind::Trait`, asks `TyCtxt::is_dyn_compatible`, and reads `explicit_super_predicates_of`. It uses `Unnormalized::skip_norm_wip` to process predicates and emits `crate::lints::MultipleSupertraitUpcastable`.

## Control Flow

`check_item` first converts the item owner to a `DefId`. It only proceeds for trait items that are dyn-compatible. It iterates explicit super predicates, keeps trait clauses, excludes `MetaSized`, and excludes default traits. If the count exceeds one, it emits the lint at the trait definition span with the trait identifier.

## Dependencies

The pass depends on HIR item kinds, type predicate APIs in `rustc_middle`, lang item checks, default-trait classification, and late lint context emission.

## Integration Points

It runs as a late lint because dyn compatibility and explicit predicates are type-system queries. The lint declaration is tied to the `multiple_supertrait_upcastable` feature gate.

## Risks

Counting only direct super predicates means indirect supertraits are not reported here. Filtering `MetaSized` and default traits is semantically important; incorrect filtering would warn on compiler-injected or non-upcast-relevant bounds.

## Test/Build Signals

Build catches query and predicate API drift. UI tests should exercise dyn-compatible traits, dyn-incompatible traits, default traits, `MetaSized`, and feature-gated lint availability.
