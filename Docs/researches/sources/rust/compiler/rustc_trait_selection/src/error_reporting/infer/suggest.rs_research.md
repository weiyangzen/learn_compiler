# Research: sources/rust/compiler/rustc_trait_selection/src/error_reporting/infer/suggest.rs

## Purpose

This file contains inference type-error suggestion helpers that are not specific to one diagnostic. It suggests fixes for missing `.await`, tuple variant patterns, field access in patterns, semicolon-caused unit returns, function item versus function pointer mismatches, `.as_ref()` conversions, let-chain syntax, and higher-ranked lifetime closure syntax.

## Important APIs/data structures

- `StatementAsExpression` classifies a semicolon removal as directly correct or requiring boxing.
- `SuggestAsRefKind` distinguishes `Option` and `Result` `.as_ref()` suggestions.
- `suggest_remove_semi_or_return_binding`, `consider_removing_semicolon`, `could_remove_semicolon`, `consider_returning_binding_diag`, and `consider_returning_binding` handle block-tail and binding-return suggestions.
- `suggest_tuple_pattern`, `suggest_await_on_expect_found`, `suggest_accessing_field_where_appropriate`, and `suggest_turning_stmt_into_expr` target common mismatch patterns.
- `suggest_function_pointers_impl` and `suggest_function_pointers` handle function definition to function pointer casting.
- `should_suggest_as_ref_kind` and `should_suggest_as_ref` detect `Option`/`Result` reference conversions.
- `suggest_let_for_letchains` and `suggest_for_all_lifetime_closure` handle syntax-oriented suggestions.

## Control flow

Most helpers inspect an `ObligationCause` and an expected/found type pair, then add a subdiagnostic if a specific pattern matches. The await helper first requires an async coroutine body and skips impl item comparison; it then compares future output types to decide whether one or both branches need `.await`. Semicolon helpers inspect HIR blocks and tail expressions, verify type compatibility, and produce suggestions to remove semicolons, box expressions, or return a binding. Function pointer suggestions compare normalized function signatures and either propose an explicit cast or emit notes that function items are distinct. `.as_ref()` detection peels references and recognizes `Option` or `Result` ADTs with compatible generic arguments.

## Dependencies

The file depends on HIR traversal and node lookup, `ObligationCauseCode`, `MatchExpressionArmCause`, `TypeError`, type normalization through `TypeErrCtxt::normalize_fn_sig`, source spans, and structured diagnostic definitions in `crate::errors`. It uses `TypeVisitableExt`, `IsSuggestable`, and type equality helpers from the inference context.

## Integration points

These helpers are called by type inference error construction code when a mismatch has enough context to offer a concrete fix. They share the `TypeErrCtxt` context with `note_and_explain.rs` and `region.rs`, especially for resolving inference variables, obtaining future outputs, normalizing function signatures, and comparing types modulo inference.

## Risks

Suggestion code is span-sensitive and can become incorrect in macro expansions or desugared HIR. The await logic must avoid suggesting `.await` outside async contexts and avoid impl comparison diagnostics. Semicolon removal must avoid changing control-flow meaning and handles boxing only in narrow cases. Function pointer suggestions must avoid intrinsics and unsuggestable signatures. `.as_ref()` detection is conservative but can miss custom wrapper types or more complex nested references.

## Test/build signals

Tests should cover async missing-await branches, match and if arms, tuple variant pattern mismatches, struct and union field access suggestions, semicolon removal, returning local bindings, function item casts, `Option::as_ref` and `Result::as_ref`, let-chain syntax, and HRTB closure syntax. Build signals are valid structured subdiagnostics and source span suggestions with appropriate applicability levels.
