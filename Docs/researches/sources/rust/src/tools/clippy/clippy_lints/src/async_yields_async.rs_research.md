# Research: sources/rust/src/tools/clippy/clippy_lints/src/async_yields_async.rs

## Purpose
This file implements `ASYNC_YIELDS_ASYNC`, which detects async blocks or async closures returning a value that itself implements `Future`, suggesting a missing `.await`.

## Important APIs/Data Structures
The pass is declared with `declare_lint_pass!(AsyncYieldsAsync => [ASYNC_YIELDS_ASYNC])`. It uses coroutine/closure HIR structures, `implements_trait`, and `Sugg` for suggestions.

## Control Flow
`check_expr` matches desugared async coroutine closures. It skips async functions with explicit return types, extracts the body expression for async blocks and async closures, resolves the `Future` trait, and checks the body expression type. If it is awaitable and the return expression is a block tail or path, it emits labeled diagnostics and suggests appending `.await`.

## Dependencies
It depends on Clippy diagnostics, async-block detection, span context walking, suggestions, trait checks, rustc HIR coroutine types, and late lint APIs.

## Integration Points
The lint works after coroutine desugaring and type checking, using the lang item for `Future`.

## Risks
It only suggests for selected return-expression shapes. Async closure desugaring details are rustc-internal and can shift. Suggestions are maybe incorrect because adding `.await` can affect borrowing and control flow.

## Test/Build Signals
Tests should cover async blocks, async closures, async functions, nested async blocks, non-Future returns, and span hygiene in macro contexts.
