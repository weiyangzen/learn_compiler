# Research: sources/rust/compiler/rustc_borrowck/src/diagnostics/region_errors.rs

## Purpose

`region_errors.rs` is the main lifetime-error reporting layer for MIR borrow checking. It converts region-inference failures into diagnostics for generic bounds, illegal placeholder outlives relations, escaping data, `FnMut` closure returns, general outlives failures, impl/dyn trait lifetime requirements, and follow-up suggestions.

## Important APIs and Data Structures

- `ConstraintDescription for ConstraintCategory` gives human-readable prefixes such as "assignment", "returning this value", or "argument".
- `RegionErrors` stores `(RegionErrorKind, ErrorGuaranteed)` pairs until reporting time and creates delayed bugs so unreported errors remain tracked.
- `RegionErrorKind` covers `TypeTestError`, `PlaceholderOutlivesIllegalRegion`, and ordinary `RegionError`.
- `ErrorConstraintInfo` packages the failing relation, blame category, and span for downstream diagnostics.
- `MirBorrowckCtxt::report_region_errors` is the top-level reporter and owns the per-body `OutlivesSuggestionBuilder`.
- `report_region_error`, `report_escaping_data_error`, `report_general_error`, and `report_fnmut_error` are the main diagnostic constructors.
- Suggestion helpers include `suggest_static_lifetime_for_gat_from_hrtb`, `add_static_impl_trait_suggestion`, `maybe_suggest_constrain_dyn_trait_impl`, `suggest_adding_lifetime_params`, `suggest_deref_closure_return`, and `suggest_move_on_borrowing_closure`.

## Control Flow

`report_region_errors` iterates collected NLL errors. Type-test errors try to name the lower-bound region and delegate to generic-bound failure reporting; if naming fails, they emit a generic "does not live long enough" diagnostic and may add GAT/HRTB `'static` advice. Placeholder errors delegate to universe-specific placeholder reporting. Ordinary region errors are reported only when `is_reported` is true, then the aggregate outlives suggestion builder is finalized after the loop.

`report_region_error` first asks region inference for the best blame constraint and path. If both sides can be converted to error regions, it gives `NiceRegionError` a chance to produce a specialized diagnostic. Otherwise it chooses between a solver debug diagnostic, the `FnMut` returned-reference diagnostic, escaping-data diagnostics for local-to-nonlocal assignment/call constraints, or the general lifetime-outlives diagnostic. It then adds variance notes, placeholder predicate notes, `Sized`/`Copy` bound details, raw pointer trait-object cast notes, and buffers the error.

Specialized reporters enrich diagnostics with HIR/type information. Escaping-data reporting names variables/upvars through `RegionInferenceContext::get_var_name_and_span_for_region`. General errors name both regions with `give_region_a_name`, classify wrong-return versus short-return cases, and add impl Trait, lifetime-param, closure-move, and closure-return-deref suggestions.

## Dependencies

The file depends on region inference (`BlameConstraint`, `TypeTest`, region definitions and paths), universal-region metadata, MIR `ConstraintCategory`/`ReturnConstraint`, HIR signatures and bounds, trait-selection nice-region helpers, obligation evaluation, diagnostic structs from `session_diagnostics`, and naming utilities from `region_name.rs`/`var_name.rs`. It also consumes `OutlivesSuggestionBuilder`.

## Integration Points

This is the bridge between NLL region inference and user diagnostics. It receives `RegionErrors` from borrow checking, asks `RegionInferenceContext` for blame and naming facts, uses `MirBorrowckCtxt` buffering APIs, and reuses type-system diagnostics for generic bound failures and trait-object lifetime advice. Placeholder errors integrate with `UniverseInfo` created during placeholder handling.

## Risks

Diagnostic quality depends on selecting the right blame constraint and naming both regions. Unwraps on region names assume universal regions can be named by earlier logic. HIR pattern matching for GAT/HRTB, dyn trait impls, closure parents, async/gen lowering, and dereference suggestions is sensitive to compiler representation changes. Some suggestions are explicitly `MaybeIncorrect`, especially adding `'static`, relaxing dyn trait requirements, adding `move`, and dereferencing closure returns after obligation re-evaluation.

## Test and Build Signals

Signals include UI tests for lifetime outlives failures, escaping closure/function data, `FnMut` returned references, GAT/HRTB implied `'static`, impl Trait and dyn Trait lifetime suggestions, variance notes for `&mut`/raw pointers/ADTs/functions, raw pointer trait-object cast lifetime errors, closure `move` suggestions, and dereferenceable closure return suggestions. Build signals include compatibility with `ConstraintCategory`, `RegionNameSource`, HIR closure/async/gen forms, and nice-region helper APIs.
