# Research: sources/rust/library/core/src/iter/adapters/map_while.rs

## Purpose
Implements `MapWhile<I, P>`, the adapter behind `Iterator::map_while`, mapping items until the closure returns `None`.

## Important APIs/data structures
- `MapWhile<I, P> { iter, predicate }`.
- Iterator item type is the `B` inside `Option<B>` returned by the predicate.
- Implements `Iterator`, `SourceIter`, and `InPlaceIterable`.

## Control flow
- `next` pulls one source item and returns the predicate result directly.
- `try_fold` delegates to the source until the predicate returns `None`, then breaks with the current accumulator.
- `fold` is generated through `impl_fold_via_try_fold`.
- Size hint keeps upper bound from the source and uses a zero lower bound.

## Dependencies
- Uses `ControlFlow`, `Try`, `NonZero`, `fmt`, `SourceIter`, and `InPlaceIterable`.

## Integration points
- Re-exported as `MapWhile`.
- Created by `Iterator::map_while`.
- In-place iteration properties are forwarded from the source.

## Risks
- `MapWhile` is not inherently fused in this file; after a `None`, later calls can continue polling the source and may yield again if the predicate later returns `Some`.
- Fold short-circuiting must match `next` semantics by stopping at the first `None`.
- Predicate side effects happen for each consumed source item, including the terminating item.

## Test/build signals
- Tests should cover non-fused behavior, fold stopping, size hints, and in-place marker propagation.
- Build signal is the stable `iter_map_while` feature.
