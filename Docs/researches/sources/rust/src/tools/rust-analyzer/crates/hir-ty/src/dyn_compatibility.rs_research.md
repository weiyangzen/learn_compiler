# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/dyn_compatibility.rs

## Purpose

This file computes whether a Rust trait can be used as a `dyn Trait` object in rust-analyzer's `hir-ty` layer. It mirrors rustc object-safety/dyn-compatibility checks closely enough for IDE diagnostics and type reasoning, but returns compact violation enums rather than full compiler diagnostics with spans. The implementation checks direct trait requirements, associated items, methods, generic associated types, `Self` references, receiver dispatchability, and non-compatible supertraits.

## Important APIs/Data Structures

- `DynCompatibilityViolation` is the public result type for trait-level failures: `SizedSelf`, `SelfReferential`, method-specific failures, associated consts, GATs, and incompatible supertraits.
- `MethodViolationCode` classifies object-unsafe method shapes, including static methods, generic methods, async methods, illegal `Self` in inputs/outputs/where clauses, RPITIT-like returns, and undispatchable receivers.
- `dyn_compatibility` returns the first violation for a trait or its supertraits, wrapping inherited failures in `HasNonCompatibleSuperTrait`.
- `dyn_compatibility_with_callback` and `dyn_compatibility_of_trait_with_callback` enumerate violations through a callback, allowing tests and diagnostics to collect all relevant failures.
- `dyn_compatibility_of_trait_query` adapts the callback form into the salsa query result shape by stopping at the first direct violation.
- `generics_require_sized_self` inspects explicit predicates and elaborated superpredicates to detect `Self: Sized`.
- `contains_illegal_self_type_reference` is a generic type visitor used across predicate, bound, signature, and where-clause checks.
- `receiver_is_dispatchable` builds a solver obligation for `DispatchFromDyn` after substituting `Self` with an unsized stand-in type.

## Control Flow

The high-level `dyn_compatibility` function first elaborates the trait's supertrait graph with the next-solver interner. For every trait in the elaborated chain, it asks the query `db.dyn_compatibility_of_trait`; a direct failure is returned as-is and an inherited failure becomes `HasNonCompatibleSuperTrait`.

The callback-based path does two phases. It first scans supertraits, then delegates to `dyn_compatibility_of_trait_with_callback` for direct checks. Direct checks report `SizedSelf` if explicit predicates imply `Self: Sized`, report `SelfReferential` if trait predicates or associated type bounds mention `Self` illegally, then iterate all associated items and dispatch to `dyn_compatibility_violation_for_assoc_item`.

Associated item checking exempts items with their own `Self: Sized` requirement. Constants are always dyn-incompatible. Type aliases are dyn-incompatible when they have generic parameters unless `generic_associated_type_extended` is enabled. Functions are analyzed by `virtual_call_violations_for_method`, which checks method shape, signature `Self` mentions, opaque return types, generic type/const parameters, dispatchable receiver obligations, and illegal own where clauses.

Receiver dispatchability is the most solver-heavy path. It constructs a fake unsized `Self` parameter, substitutes it into the receiver type, extends the parameter environment with existing predicates plus `Self: Unsize<U>`, `U: Trait<...>`, and optionally `U: MetaSized`, then asks whether `Receiver<Self>: DispatchFromDyn<Receiver<U>>` must hold modulo regions.

## Dependencies

This file depends on `hir_def` IDs, signatures, generic params, unstable features, and module/crate lookup. It relies on `rustc_type_ir` for clauses, predicates, type visitors, alias kinds, supertrait elaboration, and `Upcast` conversions into solver clauses. It uses `crate::lower::GenericPredicates` and `associated_ty_item_bounds` to retrieve lowered predicates, and the `next_solver` API for `Ty`, `TraitRef`, `ParamEnv`, binders, aliases, interning, obligations, and inference context construction.

## Integration Points

The primary integration point is the salsa query `db.dyn_compatibility_of_trait`, implemented by `dyn_compatibility_of_trait_query` and consumed by `dyn_compatibility`. Diagnostics or IDE features can use `dyn_compatibility_with_callback` to collect all violations. The file also integrates with feature gating through `UnstableFeatures::query`, generic lowering through `GenericParams::of` and `GenericPredicates`, callable signature lowering through `db.callable_item_signature`, and trait solver checks through `predicate_must_hold_modulo_regions`.

## Risks

The implementation intentionally compresses span-rich rustc diagnostics into boolean or enum results, so it may identify a failure without enough location data for precise UX. `contains_illegal_impl_trait_in_trait` is a temporary approximation that only scans return-position opaque types, so RPITIT behavior can diverge from rustc as rust-analyzer's lowering changes. `receiver_is_dispatchable` fabricates a generic parameter index with `u32::MAX`, which is called out as questionable in a FIXME and could become fragile if solver assumptions change. Toolchain compatibility around `MetaSized` is explicitly transitional. Supertrait callback handling reports `HasNonCompatibleSuperTrait(trait_)` in one callback path, which is sufficient for kind-based tests but may be surprising for consumers that expect the offending supertrait ID.

## Test/Build Signals

The adjacent `dyn_compatibility/tests.rs` file exercises most visible violation categories: associated consts, `Self` in bounds and signatures, static/generic/async-like method shapes, `Self: Sized` exemptions, GATs, inherited failures, receiver dispatchability, and rustc regression scenarios. Build correctness depends on next-solver APIs, `hir_def` signatures, lang items such as `Sized`, `Unsize`, `DispatchFromDyn`, and feature flags resolving successfully in the target crate.
