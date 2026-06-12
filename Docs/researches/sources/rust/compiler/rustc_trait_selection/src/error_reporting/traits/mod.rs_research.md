# Research: sources/rust/compiler/rustc_trait_selection/src/error_reporting/traits/mod.rs

## Purpose

This file is the trait error-reporting module root. It declares the trait diagnostic submodules, re-exports overflow reporting, defines shared helper data structures, and implements top-level fulfillment error ordering, duplicate suppression, crate-version notes, extra-impl-obligation diagnostics, dyn-compatibility diagnostics, and pretty impl-header formatting.

## Important APIs/Data Structures

- Module declarations expose `ambiguity`, `call_kind`, `fulfillment_errors`, `on_unimplemented`, `suggestions`, and private `overflow`; `pub use self::overflow::*` re-exports overflow helpers.
- `CandidateSimilarity` and `ImplCandidate` rank and store impl candidates for diagnostics.
- `GetSafeTransmuteErrorAndReason` is shared with fulfillment error reporting for transmute-specific messages.
- `FindExprBySpan` is a HIR visitor that finds an expression or type node by exact span, with optional closure-header handling.
- `ArgKind` represents function/closure argument shapes for mismatch diagnostics.
- `DefIdOrName` stores either an item `DefId` or a static name for suggestion paths.
- `TypeErrCtxt::report_fulfillment_errors` is the top-level entry for a batch of `FulfillmentError`s.
- `to_pretty_impl_header`, `report_dyn_incompatibility`, and `report_extra_impl_obligation` are shared diagnostic builders.

## Control Flow

`report_fulfillment_errors` sorts incoming errors so high-value diagnostics appear before less actionable `Sized`, `MetaSized`, `PointeeSized`, coercion, and WF fallout, while format-literal subtype failures are ordered by source location. It groups current and previously reported trait errors by expansion-insensitive spans, suppresses errors implied by another goal using `error_implies`, then emits non-expansion errors before expansion errors. Each emitted error is recorded in `reported_trait_errors` to avoid duplicates later.

`report_fulfillment_error` clones the fulfillment error, applies `do_not_recommend` rewriting for unimplemented selection and projection errors, and dispatches by `FulfillmentErrorCode`: selection, projection, ambiguity, overflow, subtype, const equate, and cycle.

The dyn-compatibility path builds E0038, labels unique violations, suggests `impl Trait` in function signatures, offers enum/direct-type alternatives for closed local trait impl sets, and adds local-trait repair suggestions. `to_pretty_impl_header` reconstructs a readable `impl ... for ... where ...;` header and explicitly accounts for sizedness-bound defaults and the `sized_hierarchy` feature.

## Dependencies

The file depends on `rustc_errors`, HIR visitors, `TyCtxt` trait and crate queries, `rustc_infer` obligation and selection error types, `rustc_session` extern crate metadata, and `rustc_data_structures` collections. It integrates with `TypeErrCtxt` state such as `reported_trait_errors` and with sibling modules through shared helper types.

## Integration Points

This is the module facade for trait diagnostics. Fulfillment collection code calls `report_fulfillment_errors`; ambiguity, projection, overflow, and selection paths are delegated to sibling implementations. `FindExprBySpan` is used by ambiguity and suggestion logic. `ArgKind` is consumed by fulfillment error helpers for closure/function arity diagnostics. Dyn compatibility reporting is called both directly from selection errors and from other trait-object checks.

## Risks

Duplicate suppression depends on the correctness of `error_implies`; overly broad implication can hide useful errors, while overly narrow implication can spam duplicates. Error sorting changes observable UI output. Dyn-to-enum suggestions assume a closed, non-blanket, small impl set and must avoid suggesting unsized or generic alternatives. `to_pretty_impl_header` mirrors trait predicate formatting and sizedness defaults, so feature-gated sizedness behavior can drift.

## Test/Build Signals

Relevant signals include UI tests for fulfillment error ordering, duplicate trait errors, dyn compatibility E0038, enum/impl suggestions for dyn-incompatible traits, extra impl requirements E0276, duplicate crate-version notes, and pretty impl candidate output. Build failures would likely follow changes in `FulfillmentErrorCode`, dyn compatibility violation APIs, HIR visitor traits, crate metadata queries, or sizedness lang items.
