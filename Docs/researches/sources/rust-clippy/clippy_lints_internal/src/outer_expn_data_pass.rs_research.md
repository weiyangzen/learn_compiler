# Research: sources/rust-clippy/clippy_lints_internal/src/outer_expn_data_pass.rs

## Purpose

This internal lint detects `outer_expn().expn_data()` calls on `SyntaxContext` values and suggests the shorter/faster `outer_expn_data()` helper.

## Important APIs/Data Structures

It declares `OUTER_EXPN_EXPN_DATA` and `OuterExpnDataPass`. The pass uses `method_calls(expr, 2)` to flatten a two-method chain and `internal_paths::SYNTAX_CONTEXT` to verify the receiver type.

## Control Flow

`check_expr` first respects lint-level allowances. It then extracts method names, argument lists, and spans for two calls. A match on `[expn_data, outer_expn]` confirms the chain shape, verifies `outer_expn` has no arguments, checks the self receiver type after peeling references, and emits a machine-applicable replacement over the method suffix span.

## Dependencies

The module uses Clippy diagnostics, method-chain extraction, `is_lint_allowed`, `sym`, local path lookups, rustc HIR expressions, lint context, and `Applicability`.

## Integration Points

`lib.rs` registers this as a late pass. It pairs with the span/hygiene APIs used throughout Clippy internal code and encourages the newer `SyntaxContext::outer_expn_data` convenience API.

## Risks

The lint is narrow and only sees a two-call method chain in the expected order. Span replacement uses `spans[1].with_hi(expr.span.hi())`, so odd formatting or macro contexts could affect suggestions. Type matching protects against unrelated `outer_expn` methods.

## Test/Build Signals

Tests should cover normal chained calls, non-`SyntaxContext` receivers, arguments on `outer_expn`, allowed lint suppression, and rustfix output. Compilation catches rustc API changes in `method_calls` or `SyntaxContext`.
