# Research: sources/rust/src/tools/clippy/clippy_lints/src/large_futures.rs

## Purpose
This file implements `LARGE_FUTURES`, a pedantic lint that reports awaited futures whose computed layout size exceeds a configured threshold. The lint recommends pinning/boxing to reduce stack pressure from large coroutine states.

## Important APIs/Data Structures
The pass is `LargeFuture`, configured by `Conf::future_size_threshold`. It recognizes await desugaring through `ExprKind::Match` with `MatchSource::AwaitDesugar`, checks the `IntoFuture::into_future` call, and uses rustc layout queries to measure the future type.

## Control Flow
`check_expr` matches the HIR shape of `.await`: a match over an `IntoFuture::into_future` call with one argument. It skips macro expansions, gets the argument type, verifies it implements the `Future` lang item, computes layout size, and compares it with the threshold. If oversized, it suggests wrapping the future expression in `Box::pin(...)`.

## Dependencies
The file depends on HIR await desugaring shape, lang items for `IntoFuture` and `Future`, Clippy `implements_trait`, rustc ABI `Size`, type layout queries, source snippets, and diagnostic suggestions.

## Integration Points
`lib.rs` registers `LargeFuture::new(conf)` as a late pass. It is independent from other future lints but can overlap in user-facing async diagnostics.

## Risks
The lint relies on the precise lowered HIR shape of await expressions and on successful layout calculation. The `Box::pin` suggestion is unspecified applicability because imports, allocation policy, `no_std`, and ownership context may require changes.

## Test/Build Signals
Tests should cover awaited futures below/above threshold, async blocks and async function calls, macro-expanded awaits, non-future expressions, layout failures, and suggestion formatting. Build signals include stable access to `MatchSource::AwaitDesugar` and lang item resolution.
