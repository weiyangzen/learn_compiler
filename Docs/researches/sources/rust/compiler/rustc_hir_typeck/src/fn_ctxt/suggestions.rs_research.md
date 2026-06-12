# Research: sources/rust/compiler/rustc_hir_typeck/src/fn_ctxt/suggestions.rs

## Purpose

`suggestions.rs` is the diagnostic suggestion layer for `FnCtxt`. It does not perform primary type checking; instead, it interprets mismatched types, failed coercions, callable values, references, casts, enum wrappers, return expressions, loop tails, and common library types to attach more actionable suggestions to existing diagnostics.

## Important APIs and Data Structures

- Signature and callable helpers: `body_fn_sig()`, `extract_callable_info()`, `suggest_fn_call()`, and `suggest_two_fn_call()`.
- Tail and return diagnostics: `suggest_mismatched_types_on_tail()`, `suggest_missing_semicolon()`, `suggest_missing_return_type()`, `suggest_missing_break_or_return_expr()`, and `suggest_return_binding_for_missing_tail_expr()`.
- Conversion suggestions: `suggest_deref_ref_or_into()`, `suggest_deref_or_ref()`, `suggest_into()`, `suggest_cast()`, `suggest_clone_for_ref()`, `suggest_copied_cloned_or_as_ref()`, and `suggest_missing_unwrap_expect()`.
- Library-pattern helpers: `deconstruct_option_or_result()`, `suggest_collect()`, `suggest_option_to_bool()`, `suggest_non_zero_new_unwrap()`, `suggest_coercing_result_via_try_operator()`, and `suggest_deref_unwrap_or()`.
- Syntax-recovery suggestions: `suggest_block_to_brackets*()`, `suggest_floating_point_literal()`, `suggest_null_ptr_for_literal_zero_given_to_ptr_arg()`, `suggest_semicolon_in_repeat_expr()`, `suggest_method_call_on_range_literal()`, and `suggest_swapping_lhs_and_rhs()`.
- Supporting structures are mostly rustc diagnostic primitives (`Diag`, `MultiSpan`, `Applicability`) plus HIR/Ty values (`Expr`, `Ty`, `HirId`, `LocalDefId`, `Span`).

## Control Flow

Most methods are invoked by expression/type mismatch reporting code after an error has already been identified. A method first gates on a narrow syntactic and semantic shape, such as expected `bool` with found `Option`, expected `Box<T>` with found `T`, a callable found type, or a local expression from a non-external macro span. It then uses `FnCtxt` services to resolve inference variables, normalize types, test coercions, query trait implementation, inspect HIR parents, and probe methods or associated items.

The main high-level path for expression mismatch suggestions is `suggest_deref_ref_or_into()`. It tries direct borrow/deref suggestions, closure/function-call fixes, numeric casts, conversion methods, and `Option`/`Result` reference conversions in a priority order. Return-tail diagnostics flow through `suggest_mismatched_types_on_tail()`, which delegates to missing return type and missing `return`/`break` helpers. Specialized helpers either attach labels/notes or build single-span and multipart suggestions with an `Applicability` selected from how precise the edit is.

## Dependencies

This file depends heavily on `FnCtxt`, type inference and trait selection helpers, `rustc_middle::ty`, HIR node inspection, lang/diagnostic items, method probing, source-map span utilities, and crate-local error subdiagnostics from `crate::errors`. It also uses `rustc_hir_analysis::suggest_impl_trait`, trait error-reporting helpers, and `ReturnsVisitor` to inspect return sites.

## Integration Points

The module is included through `fn_ctxt` and extends `FnCtxt` with methods consumed by `demand`, `expr`, coercion, method-call, and other type-error reporting paths. It integrates with the diagnostic item system for `Option`, `Result`, `Iterator`, `FromIterator`, `Into`, `NonZero`, `Box`, `Pin`, and `Clone`. It also cooperates with method probing to suggest associated constants, conversion methods, and range-vs-method-call fixes.

## Risks

The largest risk is producing incorrect machine-applicable edits. Many helpers guard against external macro spans, derive expansions, unsuggestable types, ambiguous source snippets, `const` contexts, and privacy/stability of fields or associated items. Trait and coercion probes may be affected by unresolved inference variables, so the code frequently resolves variables first and downgrades to `MaybeIncorrect` or returns no suggestion. Parent-chain HIR logic is fragile around desugarings, block tails, match arms, closures, and shorthand fields.

## Test and Build Signals

Build signals include successful compilation of `rustc_hir_typeck` and no tidy failure despite the explicit `ignore-tidy-filelength` marker. Behavioral signals come from UI diagnostics: expected stderr for type mismatches, return-type errors, `Option`/`Result` conversions, reference/deref mismatches, enum wrapper suggestions, numeric literal suggestions, repeat-expression comma fixes, range typo suggestions, and macro cases where suggestions must be suppressed or downgraded.
