# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/manual_try_fold.rs

## Purpose
Detects `Iterator::fold` over an accumulator type that implements `Try` and suggests `Iterator::try_fold`.

## Important APIs/Data Structures
The entry point is `check(cx, expr, init, acc, fold_span, msrv)`. It uses the lang item `try_trait` and trait implementation checks for the initial accumulator type.

## Control Flow
The lint rejects external macro spans, requires an `Iterator` method, verifies the init type implements `Try`, matches the initializer as a constructor call, requires a closure accumulator, checks the `ITERATOR_TRY_FOLD` MSRV, and rejects proc-macro origins. It extracts closure argument source and the successful inner initializer argument when possible, then suggests `try_fold(init, args ...)` with placeholders.

## Dependencies
Uses Clippy diagnostics, proc-macro detection, MSRV, span source text, trait implementation checks, HIR constructor matching, lint context source map access, and symbols.

## Integration Points
Called from method linting for `fold`. Emits `MANUAL_TRY_FOLD`.

## Risks
The suggestion is placeholder-based because converting the closure body from `fold` to `try_fold` may require manual changes. Constructor matching is conservative.

## Test/Build Signals
Tests should include `Option`, `Result`, custom `Try` if available, old MSRV, macro spans, closure source extraction failures, and non-try accumulator types.
