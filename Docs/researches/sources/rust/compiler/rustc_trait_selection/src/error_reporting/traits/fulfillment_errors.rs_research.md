# Research: sources/rust/compiler/rustc_trait_selection/src/error_reporting/traits/fulfillment_errors.rs

## Purpose

This file is the main implementation of trait fulfillment error reporting. It turns failed obligations from trait selection, projection normalization, const evaluation, signature matching, dyn compatibility, and ambiguity into user diagnostics, then layers cause notes and suggestions for common Rust patterns.

## Important APIs/Data Structures

- `TypeErrCtxt::report_selection_error` reports a `SelectionError` for a `PredicateObligation`; it is the largest dispatch point in the file.
- `TypeErrCtxt::apply_do_not_recommend` hides implementation details marked as not recommended by rewriting an obligation to its parent cause and predicate.
- `TypeErrCtxt::report_projection_error` builds E0271 diagnostics for associated type/const projection mismatches and `AliasRelate` mismatches.
- `TypeErrCtxt::fuzzy_match_tys`, `find_similar_impl_candidates`, and `report_similar_impl_candidates` support candidate suggestions.
- `TypeErrCtxt::note_obligation_cause` attaches obligation backtraces, async-await notes, unsized-bound suggestions, and stashed associated-type suggestions.
- `GetSafeTransmuteErrorAndReason` and the safe-transmute helpers refine diagnostics for the `Transmute` lang item.
- Function-like helpers such as `get_fn_like_arguments`, `report_arg_count_mismatch`, and `type_implements_fn_trait` support closure/function call mismatch reporting.

## Control Flow

For `SelectionError::Unimplemented`, `report_selection_error` first rewrites well-formedness causes when HIR WF checking can provide a better cause. It handles special early cases such as stricter impl obligations and const-param WF errors. Trait predicates then choose between leaf and root obligations, prefer more user-relevant root obligations when appropriate, apply specialized closure-kind diagnostics, evaluate `#[rustc_on_unimplemented]`, and construct an E0277 message. The diagnostic is then enriched with `?` conversion context, safe transmute analysis, missing impl explanations, tuple/Fn trait messages, derive suggestions, deref/reference/clone/call/cast suggestions, crate-version notes, async and await hints, and fallback notes.

Other predicate kinds are routed separately. Host-effect clauses use `report_host_effect_error`, dyn compatibility uses `report_dyn_incompatibility`, WF predicates are only directly reported with the next solver, and unexpected predicate kinds use `span_bug!` because they should have been lowered into different fulfillment errors.

Projection errors probe normalization to find a concrete expected/found pair, then create detailed messages for `FnOnce::Output`, `Future::Output`, and `Iterator::Item` when possible. Signature mismatch errors distinguish cyclic signatures, argument count mismatches, tuple-vs-individual closure arguments, and normal closure argument type mismatches.

## Dependencies

This file depends heavily on `TypeErrCtxt`, `InferCtxt`, `ObligationCtxt`, `SelectionContext`, HIR nodes and visitors, `TyCtxt` lang items and diagnostic items, `rustc_errors` diagnostic builders, `rustc_transmute`, const-evaluation error types, projection and trait selection data structures, and sibling modules for suggestions, dyn compatibility, on-unimplemented diagnostics, and overflow handling.

## Integration Points

`mod.rs::report_fulfillment_error` dispatches selection and projection failures into this file. The file calls back into shared helpers from `mod.rs` for dyn incompatibility, crate-version comparison, impl-candidate presentation, and argument structures. It uses `on_unimplemented.rs` to evaluate trait-provided custom messages. It is also a major consumer of suggestion helpers from `suggestions.rs` through many `self.suggest_*` calls.

## Risks

This is high-risk diagnostic code because it probes the trait solver to improve messages and must avoid changing inference state except when intentionally committing. It contains many heuristics for choosing root versus leaf obligations, suppressing duplicate errors, handling tainted contexts, and presenting suggestions. Small changes can regress UI output, emit duplicate diagnostics, hide the primary error, or trigger query cycles through HIR/typeck access. Safe transmute reporting depends on layout analysis and must avoid contradicting earlier solver results.

## Test/Build Signals

Strong signals are compiler UI tests for E0271, E0277, E0059, E0593, const generic evaluatability, closure and async closure trait mismatches, `?` error conversions, missing `From`/`TryFrom`, dyn compatibility fallout, duplicate crate versions, safe transmute, derive suggestions, and similar impl candidates. Compile failures commonly indicate changes in `SelectionError`, `ObligationCauseCode`, `PredicateKind`, HIR node shapes, diagnostic APIs, or solver probing APIs.
