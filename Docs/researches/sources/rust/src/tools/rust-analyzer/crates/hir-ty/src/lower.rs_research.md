# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/lower.rs

## Purpose
This file lowers HIR type syntax, item signatures, generics, bounds, impl traits, dyn traits, fields, const parameters, defaults, and callable signatures into `next_solver` types, clauses, regions, constants, and stored binders. It is the main bridge from `hir_def` syntax/signature data to the solver-facing type model.

## Important APIs/data structures
- `TyLoweringContext<'db, 'a>` carries the database, interner, resolver, expression store, owner IDs, generic cache, binder depth, impl-trait state, diagnostics, lifetime-elision mode, parameter restrictions, anonymous consts, and optional infer-var behavior.
- `TyLoweringInferVarsCtx` lets inference-backed lowering allocate type, const, and region variables, with optional access to `InferenceTable`.
- `LifetimeElisionKind` encodes context-specific lifetime elision policies for functions, consts, statics, paths, errors, and inference.
- `ImplTraits`, `ImplTrait`, `ImplTraitLoweringMode`, and `ImplTraitId` support RPIT/TAIT-style opaque type lowering and predicate retrieval.
- `TyLoweringResult<T>` packages a lowered value with diagnostics and defined anonymous constants.
- Query-facing IDs and outputs include `TyDefId`, `ValueTyDefId`, `GenericPredicates`, `GenericDefaults`, `TypeAliasBounds`, and `SupertraitsInfo`.

## Control flow
The central path starts with `TyLoweringContext::lower_ty_ext`, which matches `TypeRef` variants and builds solver types for never, tuples, paths, generic params, pointers, arrays, slices, references, placeholders, fn pointers, dyn traits, impl traits, and errors. Path lowering delegates to `lower/path.rs` through `PathLoweringContext`. Bounds are lowered with `lower_where_predicate` and `lower_type_bound`, producing trait, projection, and outlives clauses while tracking explicit `?Sized`.

`lower_dyn_trait` collects a principal trait, auto traits, projection bounds, and an object lifetime, elaborates supertraits to order associated type projections, then builds `BoundExistentialPredicates`. `lower_impl_trait` creates an opaque alias and stores its predicates, adding implicit `Sized` unless suppressed. Query functions then use the context to lower item self types, type aliases, const/static types, field types, const-param types, generic defaults, generic predicates, type alias bounds, and callable signatures.

## Dependencies
The file depends on `hir_def` signatures, generic parameter data, paths, type refs, resolvers, lang items, and IDs; `hir_expand::Name`; `consteval` for anonymous constants and const paths; local `generics`; `InferenceTable`; `next_solver` binders/types/clauses/generic args; `rustc_type_ir` folding/elaboration/binder types; `rustc_abi::ExternAbi`; `thin_vec`, `smallvec`, `la_arena`, and salsa tracked queries.

## Integration points
Lowering feeds almost every other part of `hir-ty`: `db.ty`, `db.value_ty`, `db.callable_item_signature`, `db.field_types`, `db.trait_environment`, `db.generic_defaults`, `db.generic_predicates`, `db.impl_self_ty`, and opaque-type predicates. Inference uses the same lowering context with infer-var allocation for user-written and placeholder types. Layout consumes lowered field, alias, and parameter-environment data. Diagnostics from `lower/diagnostics.rs` are attached to `TyLoweringResult`.

## Risks
The file has many FIXME comments around diagnostics, HRTB lifetime handling, dyn trait conflicts, default object bounds, dummy spans, and incomplete normalization. Binder depth handling is subtle, especially for nested `impl Trait`, dyn trait existential predicates, and associated type projections. Generic predicate ordering is intentional and used by accessor slicing, so changes can break downstream assumptions. Cycle results deliberately replace malformed recursive aliases/self types with errors or empty data.

## Test/build signals
No tests live in this file, but it is exercised by nearly all `hir-ty` tests: type inference, diagnostics, associated types, trait solving, layout, const eval, and callable signature tests. Build-time salsa query signatures are also important signals because many database queries route through this module.
