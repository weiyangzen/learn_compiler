# Research: sources/rust/compiler/rustc_lint/src/impl_trait_overcaptures.rs

## Purpose

`impl_trait_overcaptures.rs` implements lints for Rust 2024 `impl Trait` capture rule changes. `IMPL_TRAIT_OVERCAPTURES` warns, before Edition 2024, when a return-position opaque type will begin capturing in-scope lifetimes that were not previously captured. `IMPL_TRAIT_REDUNDANT_CAPTURES` warns, in Edition 2024, when explicit `use<...>` precise-capturing syntax captures everything already captured by default and is therefore redundant.

## Important APIs and Data Structures

- `IMPL_TRAIT_OVERCAPTURES`: allow-by-default future-incompatible lint for `rpit-lifetime-capture`.
- `IMPL_TRAIT_REDUNDANT_CAPTURES`: allow-by-default lint for redundant precise-capturing syntax.
- `ImplTraitOvercaptures`: late lint pass registered for both lints.
- `check_fn`: entry point for free functions, impl methods, and trait methods.
- `ParamKind`: records early-bound parameters, free late-bound function lifetimes, and late-bound parameters inside nested binders.
- `VisitOpaqueTypes`: a type visitor that finds relevant opaque aliases in function signatures and bounds.
- `FunctionalVariances`: computes lifetime variance using the type-relation framework so outlives-related overcapture cases can be filtered.

## Control Flow

The pass hooks `check_item`, `check_impl_item`, and `check_trait_item`, and calls `check_fn` only for function-like items. `check_fn` gathers all generics from the function and its parent chain, adds named late-bound function lifetimes from the signature, liberates late-bound regions, and visits the signature with `VisitOpaqueTypes`.

`VisitOpaqueTypes` tracks binder nesting by adding and removing bound variables around `visit_binder`. In `visit_ty`, it follows RPITIT projections and local opaque aliases owned by the current function, while guarding against infinite recursion with a `seen` set. For pre-2024 opaques without `use<...>`, it computes captured parameters from invariant opaque generics, compares them with all in-scope parameters, filters lifetimes that are harmless due to contravariance and outlives relations, and emits `IMPL_TRAIT_OVERCAPTURES` if anything remains. It also visits opaque bounds so nested opaques are covered.

For Edition 2024 opaques with `use<...>`, the visitor resolves explicitly captured arguments back to parent parameters. If every in-scope parameter is explicitly captured, it emits `IMPL_TRAIT_REDUNDANT_CAPTURES` with a machine-applicable removal span.

## Dependencies

The file depends on HIR item and opaque-type metadata, type visitation and relation APIs, inference and outlives environment construction, `FxIndexMap`/`FxIndexSet` collections, `LazyCell` for expensive computations, and trait-selection diagnostic helpers such as `impl_trait_overcapture_suggestion`.

## Integration Points

`ImplTraitOvercaptures` is included in the builtin module late lint pass in `lib.rs`. It uses the late lint traversal from `late.rs`, but much of its work is type-level rather than HIR subtree scanning. Diagnostics are emitted through `tcx.emit_node_span_lint` on the opaque type HIR id and use suggestion builders from trait selection.

## Risks

This lint depends on precise modeling of generic parameters, variance, opaque ownership, RPITIT projections, and lifetime mapping between opaque and parent scopes. Incorrect filtering could either miss migration hazards or create noisy warnings. The code deliberately ignores late-bound args from inner binders for capture purposes, which is an important limitation. Suggestion correctness depends on `impl_trait_overcapture_suggestion` returning valid `use<...>` edits for the opaque.

## Test/Build Signals

Build signals include successful type-relation implementation, diagnostic construction, and late-pass registration. Behavioral coverage should include pre-2024 RPIT overcapture, nested opaques in bounds, RPITIT projections, async fn return opaques that mention RPITs, outlives/variance filtering, existing `use<...>` suppression before 2024, and redundant `use<...>` removal in Edition 2024.
