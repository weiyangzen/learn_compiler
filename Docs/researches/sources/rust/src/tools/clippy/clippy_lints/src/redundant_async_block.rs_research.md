# Research: sources/rust/src/tools/clippy/clippy_lints/src/redundant_async_block.rs

## Purpose
Implements `REDUNDANT_ASYNC_BLOCK`, suggesting that `async { future.await }` be replaced by the future itself when the wrapper block only awaits one future.

## Important APIs/Data Structures
`desugar_async_block` recognizes HIR closures representing async blocks and returns the body only if captures are by value. The lint also uses `desugar_await` to locate the awaited expression.

## Control Flow
`check_expr` skips external macros, identifies async block desugarings, peels trivial blocks, verifies that the body is a single await, checks that the awaited expression implements `Future`, and rejects problematic side effects unless nested async blocks are involved.

## Dependencies
Uses `clippy_utils` async/await desugaring helpers, source snippet context walking, trait checks, rustc HIR closure/coroutine kinds, and closure capture information.

## Integration Points
Registered as a standalone late lint. It relies on rustc coroutine desugaring conventions for async blocks and the `Future` lang item.

## Risks
Async capture mode, side effects before polling, macro context, and `IntoFuture` versus `Future` semantics can change behavior if handled too broadly. The implementation is conservative on these points.

## Test/Build Signals
Tests should cover simple redundant async blocks, captures by reference/value, side-effectful expressions, nested async blocks, `IntoFuture`-only types, macro spans, and await span contexts.
