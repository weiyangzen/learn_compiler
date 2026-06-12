# Research: sources/rust-clippy/clippy_lints/src/async_yields_async.rs

## Purpose
This file implements `ASYNC_YIELDS_ASYNC`, warning when an async block or async closure returns a value that is itself awaitable, usually indicating a missing `.await`.

## Important APIs/data structures
The pass `AsyncYieldsAsync` matches coroutine closures. It uses `CoroutineKind`, `CoroutineDesugaring`, `CoroutineSource`, `implements_trait`, `Sugg`, and `span_lint_hir_and_then`.

## Control flow
`check_expr` filters to async coroutine closures, skips `async fn`, extracts the effective body expression for async blocks or async closures, retrieves the `Future` lang item, checks whether the body expression type implements `Future`, narrows suggestions to block trailing expressions or paths, adjusts spans to the outer context, and suggests appending `.await`.

## Dependencies
It depends on rustc HIR coroutine desugaring details, type checking for the async body, future lang item availability, and source-span context walking.

## Integration points
The lint runs late after async lowering has HIR/type information but still maps diagnostics to user-written spans.

## Risks
Async closure body extraction is tied to current desugaring shape. The lint skips explicit `async fn` returns and many complex expression forms.

## Test/build signals
UI tests should cover async blocks, async closures, nested async blocks, path returns, non-Future returns, and suggestion spans.
