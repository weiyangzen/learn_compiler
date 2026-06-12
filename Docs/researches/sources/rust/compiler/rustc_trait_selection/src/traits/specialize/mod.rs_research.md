# Research: sources/rust/compiler/rustc_trait_selection/src/traits/specialize/mod.rs

## Purpose

`specialize/mod.rs` owns query-level specialization logic for trait impls. It determines whether specialization features are enabled, proves that one impl specializes another, translates generic arguments between selected and defining impls or traits, builds specialization graphs for traits, and reports overlap conflicts or future-compatibility lints.

## Important APIs and Data Structures

- `OverlapError` captures the conflicting impl, overlap trait ref, optional concrete self type, intercrate ambiguity causes, placeholder involvement, and overflowing predicates.
- `translate_args()` and `translate_args_with_cause()` map generic args from a selected source impl to a target impl or trait node in the specialization hierarchy.
- `fulfill_implication()` proves that a target impl applies under a source trait ref and returns resolved target args.
- `specialization_enabled_in()` checks the crate feature gates for `specialization` or `min_specialization`.
- `specializes()` proves the subset relation from a specializing impl to a parent impl.
- `specialization_graph_provider()` builds the `specialization_graph_of` query result.
- Diagnostic helpers report E0119 conflicts, negative/positive impl conflicts, placeholder notes, recursion-limit suggestions, and `COHERENCE_LEAK_CHECK` future-compat lints.

## Control Flow

Argument translation starts from the selected impl's instantiated trait ref. If the target node is the same impl, the original args are reused. If the target is an ancestor impl, `fulfill_implication()` freshens target args, normalizes source and target trait refs, equates them, registers target predicates, evaluates obligations without ambiguity, and resolves target args. Trait targets use the source trait ref args directly, then `rebase_onto()` preserves method generics.

`specializes()` first checks feature gating and polarity compatibility. It then creates a non-body-analysis inference context, assumes the specializing impl's param env, normalizes the specializing trait ref, freshens parent args, equates the parent trait ref, and proves all parent predicates. If the parent impl is conditionally const, the specializing impl must also be conditionally const and must satisfy the parent's const conditions as host-effect obligations.

`specialization_graph_provider()` collects all impls for a trait, sorts them in a deterministic crate/definition order, inserts local impls into a `Graph`, records remote impl parent links from metadata, and emits overlap diagnostics for insertion errors or future-incompatible overlap warnings.

## Dependencies

This module depends on `specialization_graph.rs` for graph insertion and graph types re-exported from `rustc_middle`, `coherence::overlapping_trait_impls()` for overlap detection, `ObligationCtxt` for normalization and obligation evaluation, `TyCtxtInferExt` for inference contexts, feature gates and lint infrastructure, and error-reporting helpers such as `to_pretty_impl_header` and `NegativePositiveConflict`.

## Integration Points

`tcx.specializes()` is used by specialization graph insertion and candidate winnowing in trait selection. `specialization_graph_provider()` provides the trait specialization graph query consumed by trait definition ancestor walks and associated-item lookup. `translate_args()` is used when a selected impl inherits default associated items or methods from an ancestor impl or trait. Overlap reporting integrates with coherence diagnostics and intercrate ambiguity hints collected during selection.

## Risks

Subset proofs must be conservative: accepting a non-subset impl as specializing another can make overlapping impls coherent when they are not. Feature and `allow_internal_unstable` checks control whether specialization is legal across crates. Const-specialization checks must prevent a child impl from being const in fewer cases than the parent. `fulfill_implication()` treats ambiguous obligations as failure and ICEs in translation when the already-built graph promised specialization; changes can expose latent graph/query cycles. Diagnostic paths must suppress reports for already-errored trait refs while still catching real E0119 conflicts.

## Test and Build Signals

Important signals include specialization and min-specialization UI tests, overlap/coherence tests, negative impl conflict tests, conditional const impl tests, incremental query tests for specialization graphs, and diagnostics involving upstream/downstream ambiguity. Build failures usually involve query provider signatures, `ObligationCtxt` APIs, or graph type changes. Behavioral failures show as missing E0119 errors, incorrect future-compat lints, wrong default item dispatch, or ICEs while translating ancestor args.
