# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/ok_expect.rs

## Purpose
This helper implements `OK_EXPECT`, warning on `result.ok().expect(...)`. Calling `expect` directly on the `Result` preserves the error value in the panic message when the error type implements `Debug`.

## Important APIs/Data Structures
- `check(cx, expr, recv, recv_inner)` is the entry point.
- `get_error_type(cx, ty)` extracts `E` from `Result<T, E>`.
- `has_debug_impl` ensures direct `Result::expect` is available with the required error formatting bound.
- Span trimming removes only the `.ok()` portion from the chain.

## Control Flow
The check computes the type of the expression before `.ok()`, extracts its `Result` error type, verifies that the error type implements `Debug`, and trims the `.ok()` span from the receiver. It then emits a lint on the full `.ok().expect()` expression and suggests deleting `.ok()` while extending over surrounding whitespace.

## Dependencies
Dependencies include HIR expressions, type matching against the `Result` diagnostic item, Clippy type helper `has_debug_impl`, `LintContext` for source-map access, and diagnostic suggestion APIs.

## Integration Points
`mod.rs` invokes this helper from the `.expect(_)` branch when the receiver is a zero-argument `.ok()` method call. It passes both the `.ok()` call receiver and the original `Result` expression.

## Risks
The suggestion depends on accurate span trimming from the original result expression to the `.ok()` call. The `Debug` gate is necessary because `Result::expect` requires debug formatting for errors. The lint note in `mod.rs` mentions MSRV compatibility, but this helper itself performs only type-based checks.

## Test/Build Signals
Tests should cover `Result<T, E>.ok().expect`, error types without `Debug`, non-`Result` `ok` methods, whitespace around `.ok()`, and suggestion deletion. Build signals include `Ty` layout for ADTs and `has_debug_impl` availability.

