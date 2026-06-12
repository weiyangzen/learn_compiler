# Research: sources/rust-clippy/clippy_lints/src/redundant_async_block.rs

## Purpose
This file implements `REDUNDANT_ASYNC_BLOCK`, which finds `async { future.await }` blocks that can be replaced by the future itself.

## Important APIs/Data Structures
The main helper is `desugar_async_block`, which recognizes async blocks as coroutine closures and returns their body only when captures are by value. The pass uses `desugar_await`, `peel_blocks`, and `walk_span_to_context` to identify the awaited expression and produce a local-context snippet.

## Control Flow
`check_expr` ignores external macros, unwraps a desugared async block, checks whether the block body is exactly an await, verifies the awaited expression has the same context, confirms the awaited type implements `Future`, filters side-effectful expressions unless they are async blocks themselves, and then suggests the awaited future expression.

## Dependencies
It depends on rustc coroutine/closure HIR details, closure capture metadata, lang item lookup for `Future`, Clippy await/block helpers, type trait implementation checks, and source span utilities.

## Integration Points
The lint is a standalone late expression pass. Its behavior is tied to rustc's async-block desugaring and capture analysis.

## Risks
Removing an async block can change capture timing or side-effect timing. The implementation mitigates this by requiring by-value captures and rejecting side-effectful awaited expressions except nested async blocks.

## Test/Build Signals
Tests should cover simple redundant blocks, by-reference captures, side-effectful futures, nested async blocks, macro spans, and types that implement only `IntoFuture` but not `Future`. Build risks are rustc coroutine-kind and capture-data API changes.
