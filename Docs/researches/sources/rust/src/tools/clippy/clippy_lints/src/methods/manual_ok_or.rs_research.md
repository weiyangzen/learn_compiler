# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/manual_ok_or.rs

## Purpose
Detects `Option` patterns that manually construct a `Result` with `map(Ok).unwrap_or(Err(e))` and suggests `.ok_or(e)`.

## Important APIs/Data Structures
The entry point is `check(cx, expr, recv, or_expr, map_expr)`. Helper `is_ok_wrapping` recognizes either the `Ok` constructor path or a closure that wraps its parameter in `Ok`.

## Control Flow
The lint verifies the method implementation belongs to `Option`, the unwrap fallback is `Err(arg)`, and the map expression wraps values in `Ok`. It then obtains source text for the receiver and error argument, reindents multiline error expressions, and emits `MANUAL_OK_OR` with `recv.ok_or(err)`.

## Dependencies
Uses Clippy diagnostics, source-text and indentation helpers, HIR constructors, lang items `ResultOk`/`ResultErr`, method implementation lookup, and spans.

## Integration Points
Called from method-chain recognition for `map(...).unwrap_or(...)`. It emits through the parent methods lint.

## Risks
Requires source text for machine-applicable output; generated or unavailable source may skip linting. It only handles `ok_or`, not lazy `ok_or_else`.

## Test/Build Signals
Tests should include constructor path and closure forms, multiline error arguments, non-`Option` receivers, non-`Ok` maps, and `Err` shapes that should not match.
