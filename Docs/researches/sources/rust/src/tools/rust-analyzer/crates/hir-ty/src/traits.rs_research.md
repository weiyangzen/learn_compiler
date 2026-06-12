# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/traits.rs

## Purpose

This file provides `hir-ty` helper APIs around trait solving, function trait language items, inherent impl coherence, and trait impl orphan-rule checking. It is explicitly centered on the next trait solver and exposes a few APIs intended for the outer `hir` layer rather than internal `hir-ty` use.

## Important APIs and Data Structures

- `ParamEnvAndCrate<'db>` pairs a `ParamEnv` with the crate used to build a `DbInterner`.
- `StoredParamEnvAndCrate` stores the same pair across query boundaries by storing clauses as `StoredClauses`.
- `structurally_normalize_ty` normalizes alias types through `ObligationCtxt::structurally_normalize_ty` and replaces unresolved inference variables with errors.
- `FnTrait` enumerates `FnOnce`, `FnMut`, `Fn`, `AsyncFnOnce`, `AsyncFnMut`, and `AsyncFn`; `method_name` maps variants to call method symbols, and `get_id` maps them to lang item trait ids.
- `implements_trait_unique` and `implements_trait_unique_with_args` build a trait obligation in an inference context and ask whether it must hold modulo regions.
- `is_inherent_impl_coherent` enforces local/incoherent inherent impl rules.
- `check_orphan_rules` checks whether a trait impl satisfies local trait/local self-type orphan constraints, including fundamental wrapper unwrapping.

## Control Flow

Trait query helpers first construct a `DbInterner` using the target crate, then build a non-body-analysis inference context. `implements_trait_unique_impl` creates or receives generic args, forms a `TraitRef`, wraps it in an `Obligation`, and delegates to `predicate_must_hold_modulo_regions`.

`is_inherent_impl_coherent` reads the impl self type, classifies built-in, ADT, dynamic, and other self types, and determines whether inherent impls are allowed in the current crate. If the basic locality check fails, it checks `rustc_has_incoherent_inherent_impls` flags on primitive-like types, ADTs, or trait objects and then requires all associated items to be marked `rustc_allow_incoherent_impl`.

`check_orphan_rules` returns true for inherent impls and local traits. For foreign traits, it scans the trait-ref type arguments, unwraps references and fundamental structs, and accepts the impl when the first relevant self/trait argument exposes a local ADT, a local dynamic trait principal, or an error type.

## Dependencies

The file depends on `hir_def` ids, signatures, flags, lang items, def maps, and lookup/module ownership APIs. It uses `hir_expand::name::Name`, symbol names from `intern::sym`, `base_db::Crate`, and next-solver types from `crate::next_solver`, including `DbInterner`, `GenericArgs`, `ParamEnv`, `StoredClauses`, `Ty`, `TyKind`, `InferCtxt`, `Obligation`, and `ObligationCtxt`.

Rustc type-ir integration supplies `TypingMode`, `TraitRef`, and inherent predicate support.

## Integration Points

- `hir` can call `implements_trait_unique*` with `ParamEnvAndCrate` to answer trait implementation questions.
- Function and closure inference can use `FnTrait` to map closure kind to call method and lang item.
- Method resolution and diagnostics rely on coherent inherent impl filtering to avoid exposing illegal impl items.
- Trait impl validation uses `check_orphan_rules` for orphan-rule diagnostics and filtering.
- Stored parameter environments support salsa-friendly query storage while retaining a cheap `ParamEnvAndCrate` view.

## Risks

- `implements_trait_unique_impl` uses `TypingMode::non_body_analysis()` with a FIXME suggesting `PostAnalysis`; changing typing mode can affect solver certainty.
- `structurally_normalize_ty` only handles alias inputs and replaces remaining inference with error, which is suitable for exported APIs but can lose detail if used internally.
- `is_inherent_impl_coherent` mirrors rustc attributes and locality rules; missing a flag or item kind can expose methods that should be hidden.
- `check_orphan_rules` has a FIXME for uncovered type-parameter coverage, so it is intentionally incomplete relative to full Rust orphan rules.
- Fundamental unwrapping currently handles references and fundamental structs; new fundamental forms would need explicit handling.

## Test/Build Signals

There are no in-file tests. Build success checks API compatibility with signature flag types, next-solver APIs, and lang item mappings. Behavioral signals should come from trait, method-resolution, and diagnostics tests that cover local versus foreign trait impls, primitive and ADT inherent impl coherence, incoherent impl attributes, function trait method names, async function traits, alias normalization, and orphan-rule edge cases.
