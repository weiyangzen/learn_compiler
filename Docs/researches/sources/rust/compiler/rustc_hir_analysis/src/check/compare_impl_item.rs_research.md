# Research: sources/rust/compiler/rustc_hir_analysis/src/check/compare_impl_item.rs

## Purpose

`compare_impl_item.rs` validates that an associated item in a trait implementation is compatible with the corresponding trait item. It dispatches by associated item kind, checks structural compatibility for methods and generics, proves predicate entailment under hybrid parameter environments, verifies associated type bounds, and collects hidden types for return-position `impl Trait` in traits (RPITIT).

## Important APIs and Data Structures

- Entry point: `compare_impl_item(tcx, impl_item_def_id)` selects method, associated type, or associated const comparison.
- Method checks: `compare_impl_method`, `check_method_is_structurally_compatible`, and `compare_method_predicate_entailment`.
- RPITIT query support: `collect_return_position_impl_trait_in_trait_tys`, `ImplTraitInTraitCollector`, and `RemapHiddenTyRegions`.
- Generic and lifetime checks: `compare_number_of_generics`, `compare_generic_param_kinds`, `compare_synthetic_generics`, `check_number_of_early_bound_regions`, and `check_region_late_boundedness`.
- Associated const/type checks: `compare_impl_const`, `compare_type_const`, `compare_const_predicate_entailment`, `compare_impl_ty`, `compare_type_predicate_entailment`, `check_type_bounds`, and `param_env_with_gat_bounds`.
- Diagnostics helpers include `report_trait_method_mismatch`, `extract_spans_for_error_reporting`, `get_self_string`, `try_report_async_mismatch`, and `find_region_in_predicates`.

## Control Flow

The main query obtains the impl item, finds its trait item with `expect_trait_impl`, instantiates the impl's trait reference, and dispatches by `ty::AssocKind`. Method comparison first checks receiver shape, generic counts and kinds, argument count, synthetic `impl Trait` generic compatibility, and early/late lifetime consistency. It then builds a hybrid parameter environment from impl predicates plus trait method predicates instantiated through the impl trait reference, normalizes signatures, checks that the impl signature is compatible with the trait signature, registers impl method obligations, and resolves regions.

The RPITIT hidden-type query repeats structural checks in delayed mode, folds trait RPITIT projections into inference variables, equates trait and impl return types/signatures, proves inferred hidden types satisfy bounds, resolves regions, remaps captured lifetime parameters from trait numbering to impl numbering, and stores an `EarlyBinder<Ty>` per synthetic associated type. Associated const and associated type paths use the same pattern: build trait-to-impl args, combine impl and trait predicates into a parameter environment, normalize involved types and obligations, prove compatibility or bounds, and resolve regions.

## Dependencies

This file depends on HIR associated item metadata, `TyCtxt` queries for signatures, predicates, generics, const conditions, type bounds, RPITIT metadata, spans, and HIR nodes. It uses inference contexts, obligation contexts, normalization, fulfillment, region resolution, trait selection utilities, type folding/visiting, diagnostic builders, and error codes. It also calls `potentially_plural_count` from the parent `check` module and emits errors from `crate::errors`.

## Integration Points

`mod.rs` registers `compare_impl_item` and `collect_return_position_impl_trait_in_trait_tys` as query providers. The refinement checker in `compare_impl_item/refine.rs` consumes the collected RPITIT hidden types. Associated type validation feeds projection behavior used by trait selection, especially through `param_env_with_gat_bounds`. Diagnostics integrate with HIR spans from trait and impl items, and async mismatch handling integrates with async-fn-in-trait RPITIT lowering.

## Risks

The hybrid parameter environments are subtle: assuming the wrong predicates can either reject valid impls or accept impls with stronger requirements than the trait promised. RPITIT remapping is index-sensitive and can mis-handle captured lifetimes if trait and impl generic numbering diverge. Delayed structural errors are needed to avoid ICEs during RPITIT collection, but they can hide root causes if not paired with later diagnostics. Synthetic generics, `type const`, conditional const bounds, async fn lowering, and GAT projection normalization are all feature-heavy paths with high regression risk.

## Test and Build Signals

Useful signals include compiler UI tests for E0049, E0050, E0053, E0185, E0186, E0195, E0326, E0643, associated type bounds, GATs, async fn in traits, RPITIT hidden type inference, `impl Trait` argument desugaring, and const trait conditions. Build signals are successful `rustc_hir_analysis` compilation and query-provider wiring through `check::provide`. Runtime query signals include no delayed bugs during RPITIT collection, no leaked inference variables/placeholders after region resolution, and coherent diagnostics with local and cross-crate trait item spans.
