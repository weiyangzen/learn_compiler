# Research: sources/rust/compiler/rustc_middle/src/ty/generics.rs

## Purpose

This file defines rustc's metadata for formal generic parameters, predicates, and const conditions. It records generic parameter kinds and ordering, parent/child generic relationships, defaults, `Self` handling, predicate instantiation, and const-bound instantiation.

## Important APIs and Data Structures

- `GenericParamDefKind` distinguishes lifetime, type, and const parameters, including default and synthetic flags.
- `GenericParamDef` stores name, `DefId`, global parameter index, `pure_wrt_drop`, and kind.
- `GenericParamCount` counts lifetimes, types, and consts.
- `Generics` stores an optional parent `DefId`, parent count, own params, own `DefId`-to-index map, `has_self`, and optional late-bound-region span.
- `GenericPredicates<'tcx>` stores parent predicate source and own `(Clause, Span)` predicates.
- `ConstConditions<'tcx>` stores parent const-condition source and own `(PolyTraitRef, Span)` conditions.
- `GenericParamDef::default_value` returns an early-bound default generic argument for type or const params.
- `GenericParamDef::to_error` creates an error region, type, or const argument.

## Control Flow

Generic parameter lookup walks through parents when needed. `param_def_id_to_index` checks the own map and recursively queries parent generics. `param_at` and `params_to` choose between own params and parent params based on `parent_count`.

Counting and monomorphization checks iterate own params and optionally recurse into parents. Diagnostic helper methods `own_args_no_defaults`, `own_args`, and `check_concrete_type_after_default` slice actual argument lists according to `parent_count`, `Self`, and default-value matching.

Predicate instantiation recurses into parent predicates first, then appends own predicates instantiated with the provided `GenericArgsRef`. `instantiate_own` handles only local predicates, while identity variants preserve identity args and wrap values as `Unnormalized`. Const conditions follow the same parent-first and own-only split, returning vectors or iterators over instantiated trait refs with spans.

## Dependencies

The file depends on:

- `rustc_ast::ParamKindOrd` for parameter ordering categories.
- `rustc_hir::def_id::DefId` and spans/symbols for metadata identity.
- `rustc_data_structures::fx::FxHashMap` for parameter index maps.
- `crate::ty` for clauses, params, binders, generic args, predicate containers, `Unnormalized`, and error values.
- `tracing::instrument` for debug instrumentation of instantiation methods.

## Integration Points

`generic_args.rs` consumes `Generics` to build `GenericArgs` for items. `context/impl_interner.rs` exposes `generics_of`, predicates, and const conditions through the interner trait. Type checking, trait solving, and diagnostics query `Generics` to understand parameter order, defaults, synthetic impl Trait params, `Self`, and parent generics.

`GenericPredicates` and `ConstConditions` are the bridge from collected bounds to instantiated obligations used by selection and checking code.

## Risks

- Parameter index ordering is global across parents and own params. Incorrect `parent_count` or `index` values break substitution and slicing.
- `has_own_self` assumes only root generics can own `Self`; incorrect parent relationships can mis-slice arguments.
- Default matching in diagnostic helpers uses structural equality rather than semantic equivalence.
- Predicate and const-condition instantiation must recurse parent-first to preserve expected ordering.
- `to_early_bound_region_data`, `region_param`, `type_param`, and `const_param` ICE on kind mismatches; callers must validate parameter kind.

## Test and Build Signals

Signals include generic parameter ordering tests, default type/const parameter tests, impl Trait synthetic parameter diagnostics, predicate instantiation tests, const trait bound tests, and metadata encoding/decoding tests. Debug output from `instrument` can help diagnose duplicated or misordered predicates.
