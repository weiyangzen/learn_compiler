# Research: sources/rust/compiler/rustc_hir_analysis/src/impl_wf_check/min_specialization.rs

## Purpose

This module checks the soundness restrictions for the `min_specialization` feature. It determines whether a specializing impl is always applicable relative to its parent impl or always-applicable trait, rejecting specializations that introduce `'static`, duplicate parameters, unsupported predicates, or empty specializations over impls.

## Important APIs and Data Structures

- `check_min_specialization(tcx, impl_def_id)` is the exported entry point.
- `parent_specialization_node` finds the immediate specialization ancestor and filters out non-specialization cases.
- `check_always_applicable` orchestrates the checks.
- `get_impl_args` translates parent impl or trait arguments into the specializing impl's parameter space.
- `unconstrained_parent_impl_args`, `check_duplicate_params`, `check_static_lifetimes`, `check_predicates`, and `check_specialization_on` encode the individual rules.
- `trait_specialization_kind` reads `TraitSpecializationKind` from trait predicates.

## Control Flow

The entry point finds a parent specialization node from the trait specialization graph. If none exists, the impl does not need checking. Otherwise, `check_always_applicable` translates base args into the child impl context, derives the relevant parent argument list, then composes four checks: the child must specialize at least one item when the parent is an impl, parent args must not introduce `'static`, child parameters must not repeat in unconstrained parent args, and child predicates must be allowed.

Predicate checking elaborates predicates from the specializing impl and from the parent impl when available. It adds well-formedness predicates for implemented-trait arguments and elaborated predicates from always-applicable traits. Any remaining predicate is allowed only if it is global, an allowed marker-trait specialization, or an accepted `ConstArgHasType`; projection and unsupported predicates are rejected.

## Dependencies

The module depends on trait specialization graph APIs, trait selection's `translate_args_with_cause`, `wf::obligations`, obligation contexts, inference contexts, `constrained_generic_params`, and diagnostics such as `GenericArgsOnOverriddenImpl`, `EmptySpecialization`, and `StaticSpecialize`.

## Integration Points

`impl_wf_check::check_impl_wf` calls this only for trait impls when the `min_specialization` feature is enabled. It interacts with trait metadata (`TraitSpecializationKind::AlwaysApplicable` and marker traits), ancestor lookup, impl predicates, and WF obligation generation.

## Risks

The rules intentionally permit some marker-trait specialization that is documented as unsound but pragmatically allowed. The calculation of constrained parent args is projection-predicate-sensitive and can be affected by normalization or predicate representation changes. Predicate equality is syntactic after elaboration, so new clause kinds or solver changes may require updates. Region resolution failures during arg translation produce user-facing generic-argument diagnostics.

## Test and Build Signals

Useful tests cover duplicate parameter specialization, `'static` specialization, empty specializing impls, projection predicate rejection, always-applicable traits, unsafe specialization markers, and const-generic predicates. Build signals include successful standard library compilation with `min_specialization` and no fulfillment or region-resolution regressions from `get_impl_args`.
