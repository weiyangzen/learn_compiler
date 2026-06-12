# Research: sources/rust/compiler/rustc_lint/src/async_closures.rs

## Purpose

This file implements the `closure_returning_async_block` lint. It detects closures whose body is an async block and suggests rewriting them as async closures, which better support capture usage than a closure returning an async block.

## Important APIs/Data Structures

- `declare_lint!` defines `CLOSURE_RETURNING_ASYNC_BLOCK` as allow-by-default.
- `declare_lint_pass!` defines `AsyncClosureUsage`.
- `LateLintPass::check_expr` inspects HIR expressions for ordinary closures returning async-block coroutine closures.
- `ClosureReturningAsyncBlock` is the diagnostic struct with a label on the async block.
- `AsyncClosureSugg` is a multipart suggestion deleting the inner `async` and inserting `async ` before the closure.

## Control Flow

`check_expr` first filters for `ExprKind::Closure` with `ClosureKind::Closure`. It retrieves the body expression from HIR and peels empty wrapper blocks with only a tail expression. It then checks whether the resulting body is a closure expression representing an async block desugaring: `ClosureKind::Coroutine(Desugared(Async, Block))`.

When the pattern matches, it computes a deletion span that extends over whitespace after the async-block declaration span, then emits the lint on the original closure's function declaration span with a multipart suggestion that turns `|...| async { ... }` into `async |...| { ... }`.

## Dependencies

The pass depends on HIR closure/coroutine shapes, `LateContext`, `LateLintPass`, `rustc_span::Span`, and derive macros for diagnostics/subdiagnostics. It does not use type checking; the pattern is syntactic after HIR lowering.

## Integration Points

The pass is registered through the lint crate's normal late-lint infrastructure. Diagnostics integrate with generated lint messages in `crate::lints` style through `rustc_macros` derives and with source-map span extension for suggestion formatting.

## Risks

- The lint relies on exact HIR desugaring shape for async blocks inside closures; HIR representation changes can silently stop matches.
- The suggestion has `maybe-incorrect` applicability because capture and syntax nuances may prevent an always-machine-applicable rewrite.
- Peeling only empty blocks avoids overmatching but may miss equivalent bodies with statements or attributes.

## Test/Build Signals

Expected signals are lint UI tests for `closure_returning_async_block`, including suggestion output and cases with wrapper blocks. Build signals include `x check compiler/rustc_lint` and `x test tests/ui/lint` for diagnostics.
