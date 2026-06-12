# Research: sources/rust/compiler/rustc_trait_selection/src/error_reporting/traits/ambiguity.rs

## Purpose

This file builds diagnostics for ambiguous trait, projection, well-formedness, subtype, const, and unstable-feature obligations. Its central job is to turn `FulfillmentErrorCode::Ambiguity` cases into actionable inference errors, usually E0282, E0283, E0284, or the associated-item-specific E0790. It also computes candidate impls and where-clauses that may explain why trait selection could not choose a unique answer.

## Important APIs/Data Structures

- `CandidateSource` records either an impl `DefId` or a param-env source `Span` for an ambiguity candidate.
- `compute_applicable_impls_for_diagnostics` probes relevant impls and elaborated param-env predicates to find candidates that may satisfy the ambiguous trait obligation.
- `TypeErrCtxt::maybe_report_ambiguity` is the main diagnostic entry point. It dispatches by `ty::PredicateKind` and emits the inference or ambiguity error.
- `TypeErrCtxt::annotate_source_of_ambiguity` adds notes and span notes describing multiple matching impls or where-clauses.
- `HasNumericInferVisitor` detects integer or float inference variables so diagnostics can be downgraded when numeric fallback fallout would be noisy.

## Control Flow

For trait predicates, `maybe_report_ambiguity` first resolves inference variables, checks for already-reported errors, and ensures the trait is coherent. Sized-like ambiguity is redirected to a type-annotation-needed diagnostic. For other trait clauses, it tries to identify the first generic argument with non-region inference and uses that as the focus for E0283. It then calls `compute_applicable_impls_for_diagnostics`, trims very large candidate lists, optionally annotates multiple sources of ambiguity, and falls back to similar-impl reporting when candidate annotation is not useful.

The candidate computation creates an `ObligationCtxt`, normalizes the obligation trait ref and candidate impl trait ref, equates them, checks predicate/impl polarity, registers impl predicates, and accepts candidates whose obligations evaluate without remaining errors. Param-env candidates are found by elaborating predicates on the obligation body and equating their trait refs against the obligation.

Non-trait predicate branches produce targeted errors: WF and subtype ambiguity become E0282, projection and const-evaluatable ambiguity become E0284, `ConstArgHasType` points at the inferred const, `NormalizesTo` reports inability to normalize, and `UnstableFeature` emits the staged-API or feature-gate diagnostic. After constructing the diagnostic, the file always routes through `note_obligation_cause`.

## Dependencies

This file depends on HIR lookup and visitors for source reconstruction, `rustc_infer` obligations and binder instantiation, trait predicate elaboration, `TyCtxt` queries for impl lookup and coherence, diagnostic builders from `rustc_errors`, and `TypeErrCtxt` helpers for inference failures, similar impl candidates, cause notes, and fully-qualified path suggestions. It imports `FindExprBySpan` and `to_pretty_impl_header` from the surrounding `traits` module.

## Integration Points

`fulfillment_errors.rs` calls `maybe_report_ambiguity` for `FulfillmentErrorCode::Ambiguity { overflow: None }`. The candidate-source logic feeds diagnostics that reference impl spans, external crate names, or param-env where-clause spans. The associated-item path branch replaces a generic E0283 with E0790 when code refers to `Trait::item` without a concrete impl type. Fully qualified path suggestions hook into where-clause causes.

## Risks

The file intentionally performs approximate trait solving for diagnostics. It throws away obligations that overflow in candidate checks, filters broad candidate sets heuristically, and may hide ambiguous errors when the inference context is already tainted. Candidate ordering and filtering can therefore affect diagnostic quality without changing type-checking semantics. The HIR span search for associated-item syntax is brittle because it reconstructs syntax from spans and path segments.

## Test/Build Signals

Useful validation signals are UI tests around E0282, E0283, E0284, E0790, ambiguous impls, param-env ambiguity, ambiguous associated functions/constants/types, numeric inference fallout, and unstable feature bounds. Build breakage is most likely to show up as compiler errors against `ty::PredicateKind`, `ObligationCauseCode`, diagnostic APIs, or binder/normalization APIs.
