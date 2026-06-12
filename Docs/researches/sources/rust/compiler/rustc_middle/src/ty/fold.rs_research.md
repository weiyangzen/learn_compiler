# Research: sources/rust/compiler/rustc_middle/src/ty/fold.rs

## Purpose

This file provides reusable type folders for bottom-up transformation and bound-variable replacement. It implements `TyCtxt` helpers for instantiating late-bound regions, replacing escaping bound variables, liberating late-bound regions, shifting bound variable indices, erasing bound regions, and anonymizing binders for cache-friendly equality.

## Important APIs and Data Structures

- `BottomUpFolder<'tcx, F, G, H>` applies caller-provided closures to types, regions, and consts after recursively folding children.
- `BoundVarReplacerDelegate<'tcx>` abstracts replacement of bound regions, bound types, and bound consts.
- `FnMutDelegate<'a, 'tcx>` adapts three mutable closures into a `BoundVarReplacerDelegate`.
- `BoundVarReplacer<'tcx, D>` tracks the current `DebruijnIndex`, delegates replacements, and caches folded types in a `DelayedMap`.
- `TyCtxt::instantiate_bound_regions` replaces late-bound regions and returns both the transformed value and a map from bound regions to replacements.
- `instantiate_bound_regions_uncached`, `replace_escaping_bound_vars_uncached`, and `replace_bound_vars_uncached` are lower-level replacement entry points.
- `liberate_late_bound_regions` converts bound regions to `ReLateParam` regions scoped to a `DefId`.
- `shift_bound_var_indices` shifts bound variable indices by a fixed amount.
- `instantiate_bound_regions_with_erased` replaces late-bound regions with the common erased region.
- `anonymize_bound_vars` rebuilds a binder with anonymous bound variable kinds in first-use order.

## Control Flow

`BottomUpFolder` recursively folds a type or const first and then applies the provided operation. Regions are non-recursive and go directly to the region operation.

`BoundVarReplacer` increments `current_index` when entering a binder and decrements it when leaving. When it sees a bound type or const at the current index, it asks the delegate for a replacement, asserts that the replacement is not bound above the innermost binder, then shifts it outward to the current depth. Bound regions are similar, except a delegate-returned bound region must use `INNERMOST` and is rebuilt at the current depth.

For other types, the replacer uses `has_vars_bound_at_or_above` to skip unaffected subtrees. Folded type results are cached by `(current_index, Ty)` to avoid repeated traversal. Predicates and clauses use the same flag-based skip strategy.

The public `TyCtxt` methods choose the appropriate delegate. Region-only instantiation bugs if bound types or consts appear. Anonymization uses an `FxIndexMap` so first occurrence determines the new bound variable index and kind.

## Dependencies

The file depends on:

- `rustc_data_structures::fx::FxIndexMap` for deterministic bound-variable maps.
- `rustc_type_ir::data_structures::DelayedMap` for the replacer cache.
- `crate::ty::{Binder, BoundTy, Ty, TyCtxt, TypeFoldable, TypeFolder, TypeSuperFoldable, TypeVisitableExt}` for folding and bound-variable operations.
- `rustc_hir::def_id::DefId` for liberated late-bound region scopes.

## Integration Points

This file underpins binder manipulation throughout type checking, trait solving, borrow checking, diagnostics, and region erasure. `erase_regions.rs` calls `anonymize_bound_vars`. `context/impl_interner.rs` exposes `anonymize_bound_vars` through the `Interner` trait. Generic predicate and const-condition instantiation in `generics.rs` relies on early binders, while late-bound transformations here handle binder internals.

## Risks

- Debruijn index handling is subtle. Failing to shift in/out or shifting replacements incorrectly can capture variables or produce escaping bound variables.
- Delegate implementations must return consistent replacements for the same bound variable. The trait documentation requires this because caching assumes replacement stability.
- Region-only instantiation intentionally ICEs on bound types/consts; callers must choose the broader replacement API for higher-ranked types or consts.
- The cache key ignores delegate state beyond current index and type, so stateful delegates must still behave consistently per bound variable.
- Anonymization changes bound variable names/kinds to anonymous forms where appropriate; callers needing user-facing names should avoid it.

## Test and Build Signals

Signals include higher-ranked trait bound tests, late-bound lifetime liberation tests, trait solver canonicalization tests, region erasure tests, closure/coroutine binder tests, and debug assertions for escaping variables. ICEs mentioning unexpected bound types/consts indicate callers used the region-only path incorrectly.
