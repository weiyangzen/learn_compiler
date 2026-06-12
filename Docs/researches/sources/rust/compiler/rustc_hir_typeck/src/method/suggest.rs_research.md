# Research: sources/rust/compiler/rustc_hir_typeck/src/method/suggest.rs

## Purpose

This file implements diagnostic reporting and recovery suggestions for failed Rust method and associated-item lookup in `rustc_hir_typeck`. Its central job is to turn a `MethodError` from method probing into a user-facing diagnostic with labels, notes, imports, fully-qualified syntax, bounds, `derive` hints, receiver transformations, and special-case explanations for common mistakes.

The main entry point is `FnCtxt::report_method_error`, which handles method-call syntax (`receiver.method(...)`) and type-relative syntax (`Type::item`, pattern paths, and constructor-like paths). The file also exposes helper diagnostics used elsewhere in type checking, including `suggest_assoc_method_call`, `note_unmet_impls_on_type`, `suggest_derive`, `suggest_else_fn_with_closure`, `confusable_method_name`, and `all_traits`.

## Important APIs and Data Structures

- `FnCtxt::report_method_error(...) -> ErrorGuaranteed` is the top-level dispatcher. It extracts the method or associated-item name, receiver source, argument list, and macro context from HIR, marks in-scope trait imports as used, and routes `MethodError` variants.
- `FnCtxt::report_no_match_method_error(...) -> ErrorGuaranteed` is the main E0599 path for "no method/associated item found". It composes the base diagnostic and invokes most suggestion helpers.
- `MethodError`, `NoMatchData`, `CandidateSource`, `Mode`, `ProbeScope`, and `IsSuggestion` come from method probing. `NoMatchData` carries mode, static candidates, similar candidate, unsatisfied predicates, and out-of-scope traits.
- `SelfSource<'tcx>` records whether the failing lookup came from `QPath(&hir::Ty)` or `MethodCall(&hir::Expr)`. Many suggestions are syntax-sensitive and only apply to one source kind.
- `TraitBoundDuplicateTracker` records trait IDs seen for reference and non-reference forms of a receiver so diagnostics can condense duplicated bounds such as `T: Trait` and `&T: Trait`.
- `TraitInfo { def_id }` wraps all trait `DefId`s returned by `all_traits(tcx)` so local traits and external traits can be sorted and filtered for suggestions.
- `print_disambiguation_help(...)` builds fully-qualified syntax suggestions such as `<Type as Trait>::item(...)` or `Trait::item(...)` when multiple candidates are in scope.

The file relies heavily on `Diag`, `MultiSpan`, `Applicability`, `StashKey`, `StringPart`, and `struct_span_code_err` from `rustc_errors`; HIR nodes and visitors from `rustc_hir`; type-system APIs from `rustc_middle::ty`; and trait obligation helpers from `rustc_trait_selection`.

## Control Flow

`report_method_error` first normalizes the call-site shape by matching `tcx.hir_node(call_id)`. For method calls it records the receiver expression and method arguments; for type-relative paths it records the receiver type and any parent call arguments. It then avoids duplicate diagnostics if the receiver type already contains an error.

The top-level `MethodError` dispatch is:

- `NoMatch` calls `report_no_match_method_error`.
- `Ambiguity` emits E0034 and calls `note_candidates_on_method_error` to list and possibly disambiguate candidates.
- `PrivateMatch` emits E0624, points to the private item definition, suggests valid traits, and may suggest unwrapping wrapper types.
- `IllegalSizedBound` emits a sized-bound or mutability diagnostic, suggests imports for alternate candidates, and may suggest changing `&T` to `&mut T`.
- `ErrorReported` forwards the existing guarantee.
- `BadReturnType` is considered unreachable in this context and bugs.

`report_no_match_method_error` is the main orchestration path. It resolves inference variables, handles early special errors for range precedence and ambiguous numeric receivers, creates either a missing-writer diagnostic for `write!`/`writeln!` or a general `NoAssociatedItem` diagnostic, then layers suggestions in a stable order:

1. Labels for macro context, multiline spans, builder functions, `Future::poll`, and primitive-vs-`std` module confusion.
2. Await, raw pointer, function-call-on-receiver, and internal mutation suggestions.
3. Static associated-function candidates and associated-function syntax repair.
4. Unsatisfied predicate handling, including custom `#[rustc_on_unimplemented]` messages, type-parameter bounds, span labels, and derive suggestions.
5. Field-as-function and method-on-field suggestions.
6. Wrapper extraction suggestions for `Option`, `Result`, `RefCell`, `Mutex`, `RwLock`, `MaybeUninit`, and thread-local storage.
7. Trait import or trait implementation suggestions.
8. Enum variant typo suggestions, confusable/similar method names, dereferenced type notes, and open-ended range suggestions.

Several helpers perform focused control-flow checks. `impl_into_iterator_should_be_iterator` verifies that the receiver implements `IntoIterator` but the unsatisfied predicate expects `Iterator`; `preferred_iterator_method` chooses `into_iter`, `iter`, or `iter_mut` based on receiver projection mutability. `suggest_use_shadowed_binding_with_method` uses a local HIR visitor to find an earlier shadowed binding whose type supports the method. `lookup_segments_chain_for_no_match_method` walks a method chain backwards to label the earlier segment where the missing method would have been valid.

## Dependencies

The implementation depends on:

- HIR inspection and traversal: `hir::Node`, `ExprKind`, `PatKind`, `PathSegment`, `QPath`, `Visitor`, and `intravisit`.
- Type context and type operations: `TyCtxt`, `Ty`, `GenericArgKind`, autoderef, associated items, lang items, diagnostic items, visibility, stability, generics, and HIR ownership.
- Method probing APIs on `FnCtxt`: `lookup_probe_for_diagnostic`, `lookup_method_for_diagnostic`, `probe_for_name`, `probe_for_name_many`, `method_exists_for_diagnostic`, `associated_value`, and field-candidate helpers.
- Trait solving and obligations: `Obligation`, `FulfillmentError`, `ObligationCauseCode`, `predicate_must_hold_modulo_regions`, `type_implements_trait`, `supertraits`, and `UnsatisfiedPredicates`.
- Diagnostic infrastructure: `Diag`, `MultiSpan`, `Applicability`, custom `NoAssociatedItem` and `CandidateTraitNote` diagnostics, span snippets, source-map accessibility, and long-type path storage.
- Rust language markers: lang items for ranges, `String`, `Sized`, `Future`, `Pin`, `Box`, and diagnostic items such as `Iterator`, `IntoIterator`, `Option`, `Result`, `HashSet`, `BuildHasher`, `Arc`, `Rc`, `RefCell`, `Mutex`, and `RwLock`.

## Integration Points

This file sits between method probing and diagnostic emission. It consumes probe results from `super::probe` and `super::{MethodError, NoMatchData, CandidateSource}` and converts them into emitted diagnostics on `FnCtxt`'s diagnostic context.

It integrates with trait import tracking by inserting in-scope trait import IDs into `typeck_results.used_trait_imports` before reporting. This suppresses unrelated "unused import" noise when a trait was likely imported for the failed method call.

It integrates with trait-bound diagnostics through `UnsatisfiedPredicates`, `ObligationCauseCode`, and `rustc_on_unimplemented` custom diagnostic generation. Local item spans, derive macro call sites, impl headers, trait items, GATs, and where clauses may all become labels or notes.

It integrates with HIR source repair by relying on precise spans and snippets for machine-applicable or placeholder suggestions: associated-call syntax, fully-qualified syntax, `await.`, raw-pointer notes, missing range parentheses, numeric literal suffixes, type-parameter bounds, imports, pinning expressions, and wrapper unwrapping.

The public helper `all_traits` supplies the trait universe for import/implementation suggestions, while `suggest_else_fn_with_closure` and `suggest_assoc_method_call` are targeted recoveries triggered by other type-checking paths.

## Risks

The file is span-sensitive. Many suggestions are only correct when spans are accessible, non-macro, and recoverable as source snippets. Macro expansions, stdin/anonymous files, multiline expressions, and generated HIR paths all require conservative fallback behavior.

Suggestion ordering matters. Some helpers intentionally return early, suppress trait-import suggestions, or avoid field suggestions when unsatisfied predicates exist. Reordering can create misleading or duplicate diagnostics.

Trait and receiver probing for diagnostics is intentionally approximate in places. `suggest_traits_to_import` uses limited arbitrary-self-type alternatives and approximates coherence; `lookup_segments_chain_for_no_match_method` notes a FIXME about candidates that may not belong to the current receiver type.

Applicability must be maintained carefully. Some edits are `MachineApplicable`, while generic arguments, snippets that cannot be recovered, or constructor argument repairs must use `MaybeIncorrect` or `HasPlaceholders`.

The file touches many special cases. Adding a new diagnostic path can conflict with existing paths for `Iterator`, `IntoIterator`, `Pin`, raw pointers, `Option`/`Result`, range literals, numeric inference variables, static associated functions, and trait imports.

## Test and Build Signals

This file is compiler diagnostic code, so useful signals are UI tests that assert emitted errors, notes, labels, suggestions, and applicability. Relevant test areas include method lookup failures, E0034 ambiguity, E0599 no-method diagnostics, E0624 private item access, associated-function-as-method errors, unsatisfied trait bounds, derive suggestions, trait import suggestions, range-method precedence, numeric inference method calls, `IntoIterator` versus `Iterator`, raw pointer receiver suggestions, `Pin` receiver suggestions, and wrapper unwrapping diagnostics.

Build-level signals include successful compilation of `rustc_hir_typeck` and no diagnostic regressions in rustc UI suites. Because much of the logic depends on exact spans and source snippets, snapshot-style UI output changes are expected when behavior changes and should be reviewed for both correctness and suggestion applicability.
