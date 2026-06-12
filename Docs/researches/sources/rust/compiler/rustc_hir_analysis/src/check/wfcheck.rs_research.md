# Research: sources/rust/compiler/rustc_hir_analysis/src/check/wfcheck.rs

## Purpose

`wfcheck.rs` implements well-formedness checking for Rust HIR items after type collection. It verifies that item signatures, fields, impl headers, associated items, const parameters, static types, where clauses, receiver types, variances, GAT required bounds, and redundant lifetime relationships are coherent enough for later type checking and trait solving.

## Important APIs/Data Structures

- `WfCheckingCtxt` wraps an `ObligationCtxt`, the checked `body_def_id`, and the active `ParamEnv`; it centralizes normalization and registration of WF obligations.
- Entry points include `check_well_formed`, `check_item`, `check_foreign_item`, `check_trait_item`, `check_associated_item`, `check_static_item`, `check_type_const`, `check_where_clauses`, `check_variances_for_type_defn`, and crate-level `check_type_wf`.
- GAT bound analysis uses `check_gat_where_clauses`, `gather_gat_bounds`, `GATArgsCollector`, `ty_known_to_outlive`, and `region_known_to_outlive`.
- Receiver validation uses `ArbitrarySelfTypesLevel`, `ReceiverValidityError`, `receiver_is_valid`, and `legacy_receiver_is_implemented`.
- Unused generic diagnostics use `HasErrorDeep`, `IsProbablyCyclical`, `CollectUsageSpans`, and `report_bivariance`.
- `RedundantLifetimeArgsLint` reports lifetime parameters proven equivalent by the outlives environment.

## Control Flow

`check_type_wf` walks crate HIR items in parallel and ensures `check_well_formed` for items, impl items, trait items, foreign items, nested bodies, and opaques, then checks the entry function. `check_well_formed` first runs item type checks, then validates each own generic parameter, with special handling for const parameter types and feature-gated `ConstParamTy` requirements.

Most item-level checks enter `enter_wf_checking_ctxt`, which creates an inference context in non-body-analysis mode, rejects false global bounds when `trivial_bounds` is disabled, runs the caller's registrations, evaluates obligations, computes assumed-WF types, resolves regions with implied outlives bounds, lints redundant lifetimes, and reports region errors with a compatibility fallback.

`check_item` dispatches by HIR kind. ADTs check every field type for WF, sizedness of all non-tail fields, scalable vector restrictions, const field defaults, explicit enum discriminants, and where clauses. Traits reject associated items in marker traits, check where clauses, and run the GAT required-bound lint. Functions and methods normalize each input/output independently for better spans, register WF obligations, validate `extern "rust-call"` tuple arguments, and require sized return types for functions with bodies.

Impl checking first validates impl WF through `impl_wf_check`, then for trait impls ensures trait coherence before registering trait obligations and conditional-const where clauses; inherent impls register WF on the self type. Associated item checking handles const WF and type-const obligations, method receiver validity, associated type bounds, and defaults. Static checking enforces WF, usually `Sized`, and `Sync` for immutable non-thread-local statics.

Variance checking reports unused or recursively used generic parameters when variance analysis leaves them bivariant and unconstrained. Receiver checking compares the explicit receiver to `Self`, follows autoderef or `Receiver` chains according to feature gates, optionally includes raw pointers, and turns failure modes into targeted diagnostics.

## Dependencies

The file depends on rustc HIR, type context, inference, trait fulfillment, outlives environments, region resolution, lang items, diagnostics, feature gates, variance data, type visitors, and sibling modules for EII comparison and autoderef. It calls into `crate::impl_wf_check`, `crate::check::check`, `crate::collect::ItemCtxt`, `crate::constrained_generic_params`, and coherence queries such as `coherent_trait`.

## Integration Points

`check/mod.rs` registers `check_type_wf`, while other check code calls `check_static_item`, `check_associated_item`, `check_trait_item`, and variance checking for specific definitions. Later trait selection and borrow/type checking depend on the obligations and region constraints established here. Coherence is deliberately forced before some impl and associated item checks to avoid misleading errors after incoherent impls. EII attributes are integrated by comparing Rust definitions against declared foreign signatures.

## Risks

Normalization and region solving are high-risk because changing when obligations are registered can alter implied bounds, diagnostics, and solver behavior, especially under the next trait solver. GAT required-bound inference is conservative but subtle: it intersects requirements across trait items and may produce user-facing suggestions. Receiver validity has feature-gated behavior and can emit errors during speculative checks. ADT sizedness, packed-drop copying, scalable vectors, static `Sync`, and const-param type rules are language invariants, so relaxing or over-eagerly evaluating them can produce soundness bugs or ICEs.

## Test/Build Signals

Build signals include successful `rustc_hir_analysis` compilation across old and next trait solver modes and feature gates such as `trivial_bounds`, `arbitrary_self_types`, `arbitrary_self_types_pointers`, `adt_const_params`, `min_adt_const_params`, and `const_param_ty_unchecked`. Test signals should cover ADT field WF and DST tails, enum discriminant evaluation, function signatures, `rust-call`, statics, trait and impl where clauses, GAT missing bounds, associated item defaults, method receiver forms, unused generic parameters, redundant lifetimes, const generic type restrictions, and EII signature/static comparison diagnostics.
