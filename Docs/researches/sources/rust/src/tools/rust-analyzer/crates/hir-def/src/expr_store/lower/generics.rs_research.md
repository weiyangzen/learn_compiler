# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/expr_store/lower/generics.rs

## Purpose

This file lowers generic parameter syntax and where clauses into `hir::generics::GenericParams`. It centralizes generic collection for functions, types, impls, traits, and similar owners, including type parameters, const parameters, lifetime parameters, bounds, higher-ranked trait bounds, trait `Self`, and argument-position `impl Trait`.

## Important APIs/Data Structures

- `ImplTraitLowerFn` is a callback type used by type lowering when an `impl Trait` must either become a real opaque/placeholder type ref or an error.
- `GenericParamsCollector` owns arenas for `TypeOrConstParamData` and `LifetimeParamData`, plus accumulated `WherePredicate`s and the parent `GenericDefId`.
- `GenericParamsCollector::new` and `with_self_param` create collectors for normal generic owners and traits.
- `lower` runs parameter-list and where-clause lowering.
- `collect_impl_trait` temporarily exposes a lowering callback that turns argument-position `impl Trait` into anonymous type parameters plus where predicates.
- `finish` returns the compact `GenericParams`.

## Control Flow

`lower_param_list` iterates syntax generic parameters after cfg filtering through `ExprCollector::check_cfg`. Type parameters lower their optional defaults, allocate `TypeParamData`, create a corresponding `TypeRef::TypeParam`, and turn inline bounds into where predicates. Const parameters lower their type and optional const default. Lifetime parameters lower their lifetime reference and only allocate named lifetimes; their bounds become lifetime predicates.

`lower_where_predicates` processes each where-clause predicate target as either a type ref or lifetime ref. It captures `for<...>` lifetime names when present and lowers each bound against the target. `lower_type_bound_as_predicate` discards unsupported/error/use bounds where appropriate, emits `WherePredicate::TypeBound`, `WherePredicate::ForLifetime`, or `WherePredicate::Lifetime`, and rejects trait bounds on lifetime targets.

`lower_argument_impl_trait` is the bridge for function argument `impl Trait`: it allocates an anonymous type parameter with `TypeParamProvenance::ArgumentImplTrait`, returns a `TypeRef` to that parameter, and adds each impl-trait bound as a type-bound where predicate.

`fill_self_param` is used for traits. It allocates the synthetic trait `Self` type parameter at the expected self index and lowers trait super-bounds against that parameter.

## Dependencies

The module depends on syntax AST generic parameter and bound nodes, `ExprCollector` for cfg checks and type/lifetime/const lowering, `la_arena::Arena` for generic parameter storage, `hir_expand::name::Name`, and `crate::hir::generics` data types. It also depends on `crate::type_ref` for `TypeRef`, `TypeBound`, and lifetime/type ref IDs.

## Integration Points

The main lowerer uses this collector in `lower_generic_params`, `lower_impl`, `lower_trait`, `lower_type_alias`, and `lower_function`. Function lowering uses `collect_impl_trait` so argument-position `impl Trait` becomes generics on the function rather than a direct `TypeRef::ImplTrait`.

Type lowering calls back into this module through `ImplTraitLowerFn`, which is why this file sits between syntax-level generic declarations and expression-store type refs. The resulting `GenericParams` are consumed by generic queries, type inference, trait solving, and IDE rendering of generics.

## Risks

The collector encodes several Rust language distinctions that are easy to blur: declaration-site type parameters versus argument-position `impl Trait`, trait `Self`, HRTB lifetimes, lifetime predicates, and associated `use` bounds. Incorrect target selection or predicate filtering can produce type-system-visible changes.

Cfg filtering happens only for generic parameters in the parameter list; where-clause predicates are lowered as written. Any future cfg semantics for where predicates would need explicit handling. Lifetime parameters are only collected when they lower to `LifetimeRef::Named`, so placeholder or malformed lifetimes are intentionally skipped.

Argument-position `impl Trait` mutates the type/const arena while type lowering is in progress. Ordering of allocations matters because downstream IDs are local arena indices under the parent `GenericDefId`.

## Test/Build Signals

Useful tests include type/const/lifetime params with defaults, inline bounds, where-clause bounds, HRTBs, trait super-bounds on `Self`, argument-position `impl Trait`, nested impl-trait rejection delegated by the caller, cfg-disabled generic params, and malformed bounds. Build and type-inference tests should verify generic parameter IDs and predicates remain stable for functions, traits, impls, and type aliases.
