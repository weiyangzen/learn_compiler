# Research: sources/rust-clippy/clippy_lints/src/large_futures.rs

## Purpose
`large_futures.rs` implements `LARGE_FUTURES`. It warns when an awaited future's concrete state machine is larger than the configured threshold and suggests pinning it on the heap.

## Important APIs/data structures
`LargeFuture` stores `future_size_threshold`. The lint recognizes await desugaring through `ExprKind::Match(..., MatchSource::AwaitDesugar)` and checks `IntoFuture::into_future`.

## Control flow
`check_expr` filters to the await desugaring pattern, skips expansions, obtains the awaited argument type, verifies that it implements the `Future` lang item, computes its layout size, and compares it with `Size::from_bytes(threshold)`. Matching cases emit a suggestion wrapping the awaited expression in `Box::pin(...)`.

## Dependencies
The lint depends on HIR await desugaring structure, lang items for `IntoFuture` and `Future`, trait implementation checks, layout queries, source snippets, and suggestion diagnostics.

## Integration points
`lib.rs` registers `LargeFuture::new(conf)` as a late pass. It complements stack-size lints by targeting async state-machine size at await sites.

## Risks
Layout size may vary with compiler changes and optimizations. The suggestion may require importing `Box` or adjusting ownership and is marked unspecified. Desugaring pattern changes can break detection.

## Test/build signals
Tests should cover large and small futures, async functions and async blocks, threshold equality, macro expansions, non-future expressions, and suggestion spans. Build signals include await desugaring and layout API changes.
