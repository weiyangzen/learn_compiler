# Research: sources/rust-clippy/clippy_lints/src/methods/ok_expect.rs

## Purpose
This file implements `OK_EXPECT`, which detects `result.ok().expect("...")` and recommends calling `expect` directly on the `Result` so the panic can retain error information.

## Important APIs/Data Structures
The checker API is `pub(super) fn check(cx, expr, recv, recv_inner)`. `get_error_type` extracts the `E` type from `Result<T, E>`. The checker uses `has_debug_impl` to ensure direct `Result::expect` is available, `trim_start` to identify the `.ok()` span, and `span_suggestion_verbose` to remove that span.

## Control Flow
The dispatcher calls this checker for `.expect(...)` whose receiver is `.ok()`. The checker gets the type of the receiver inside `.ok()`, verifies it is `Result<T, E>`, verifies `E: Debug`, and trims the `.ok()` call span from the outer receiver. It extends the span across whitespace and suggests deleting `.ok()`, leaving `result.expect(...)`.

## Dependencies
Dependencies include `clippy_utils::diagnostics::span_lint_and_then`, `clippy_utils::ty::has_debug_impl`, rustc HIR expressions, `LateContext`, `LintContext` for session access, rustc type APIs, `sym::Result`, and `super::OK_EXPECT`.

## Integration Points
`mod.rs` calls this checker from the `(sym::expect, [_])` arm when `method_call(recv)` returns `Some((sym::ok, recv_inner, [], _, _))`. The same `expect` arm also handles `err_expect` and literal unwrap checks, so this lint is limited to the exact `.ok().expect(...)` chain. The lint declaration notes compiler-version compatibility behavior, while this implementation handles the local chain rewrite.

## Risks
The lint must require `E: Debug`; otherwise direct `Result::expect` may not type-check. Span trimming must be precise to remove only `.ok()` and preserve the `expect` call. If `.ok()` comes from a non-`Result` type, the diagnostic-item gate prevents false positives. Changes in `Result::expect` bounds or panic behavior could affect the rationale.

## Test/Build Signals
Tests should cover `Result<T, E>` with debug and non-debug error types, whitespace around `.ok()`, non-`Result` `.ok()` methods, and chained `.ok().expect(...)` in macro contexts. Expected suggestions should delete only `.ok()`. Build sensitivity is low apart from rustc span trimming and type representation changes.
