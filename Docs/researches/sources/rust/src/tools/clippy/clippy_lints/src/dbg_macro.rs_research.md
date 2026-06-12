# Research: sources/rust/src/tools/clippy/clippy_lints/src/dbg_macro.rs

## Purpose
This file implements `DBG_MACRO`, warning when `dbg!` remains in code, with configurable allowance inside tests.

## Important APIs/data structures
`DbgMacro` stores `allow_dbg_in_tests`, `prev_ctxt`, and `checked_dbg_call_site` to avoid duplicate reports per macro expansion. Helpers include `is_coroutine_desugar`, `is_async_move_desugar`, and `first_dbg_macro_in_expansion`.

## Control flow
`check_expr` compares syntax contexts to avoid repeated work, finds the first `dbg!` macro in the expansion backtrace, ignores external macros and coroutine desugaring, deduplicates by call-site span, and respects test allowance. It then emits a suggestion: remove a standalone `dbg!()` statement, replace expression-form `dbg!()` with `()`, replace `dbg!(x)` with `x`, or replace multi-argument `dbg!(a, b)` with `(a, b)`. `check_crate_post` clears the call-site set.

## Dependencies
It depends on Clippy config, macro backtraces, source snippets, test detection, rustc HIR expression and statement forms, syntax contexts, spans, and diagnostics.

## Integration points
It is a standalone late expression lint and integrates with macro expansion metadata rather than matching only surface syntax.

## Risks
`dbg!` expansion shape changes could break the expression-kind matching. Async and coroutine desugarings require suppression to avoid false positives. Removing standalone statements must include the semicolon when available.

## Test/build signals
Tests should cover `dbg!()`, single and multiple arguments, statement and expression positions, async move desugaring, tests with config allowance, external macros, duplicate expansion reporting, and suggestion spans.
