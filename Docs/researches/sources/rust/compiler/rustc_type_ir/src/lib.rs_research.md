# Research: sources/rust/compiler/rustc_type_ir/src/lib.rs

## Purpose

`lib.rs` is the crate root for `rustc_type_ir`. It declares the public and private module layout, re-exports the glob-style type IR surface, and defines foundational scalar/index types such as `DebruijnIndex`, `Variance`, `UniverseIndex`, `BoundVar`, `ClosureKind`, and `FieldInfo`.

## Important APIs/Data Structures

- Public modules include data structures, elaboration, errors, fast rejection, inherent traits, printing, lang items, lifting, outlives, region constraints, relation, search graph, solver, and walking.
- Private modules are re-exported as a flat type-IR API: binders, canonical forms, const/type/region kinds, flags, folds, args, inference context, interner, predicates, unnormalized values, upcasts, and visits.
- `DebruijnIndex` represents binder depth and provides shifting helpers.
- `debug_bound_var` formats ordinary and canonical bound variables.
- `Variance` and `Variance::xform` encode variance composition.
- `UniverseIndex` models placeholder name visibility and provides universe comparison helpers.
- `BoundVar` indexes variables within a binder.
- `ClosureKind` models `Fn`, `FnMut`, and `FnOnce` with lattice/extension helpers.
- `FieldInfo<I>` describes a field access target with base type, field type, variant, name, and indices.

## Control Flow

The active logic is concentrated in helper methods. De Bruijn methods shift indices in or out of binders. `Variance::xform` follows the PLDI variance-composition table. `UniverseIndex` creates the next universe and compares visibility. `ClosureKind::extends` encodes the closure trait hierarchy.

## Dependencies

The root depends on `rustc_index` newtype macros, `rustc_abi` indices, AST IR scalar types, optional nightly serialization/stable-hash macros, and all local modules.

## Integration Points

Every other module uses the re-exported root names, especially `crate as ty`. Downstream crates also use this file's flat public API rather than individual private modules. Binder, universe, variance, and closure-kind definitions are referenced by folding, visiting, relation, solver, and predicate code.

## Risks

Changing exports can break downstream users even when internal modules compile. De Bruijn shifting and universe comparison semantics are foundational for higher-ranked type correctness. Adding modules or variants must keep rustc/rust-analyzer feature gating aligned, especially the non-nightly `generic_visit` path.

## Test/Build Signals

Signals include full crate builds under nightly and non-nightly feature configurations, higher-ranked binder tests, variance-sensitive subtyping tests, closure trait inference tests, and downstream rustc/rust-analyzer compile coverage for public re-exports.
