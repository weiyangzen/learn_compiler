# Research: sources/rust/library/core/src/iter/adapters/skip.rs

## Purpose
Implements `Skip<I>`, the adapter behind `Iterator::skip`, discarding the first `n` source elements.

## Important APIs/data structures
- `Skip<I> { iter, n }` stores the source and remaining prefix count to skip.
- Implements `Iterator`, `ExactSizeIterator`, `DoubleEndedIterator`, `FusedIterator`, `TrustedFused`, `TrustedRandomAccess`, `TrustedRandomAccessNoCoerce`, `TrustedLen`, `SourceIter`, and `InPlaceIterable`.

## Control flow
- `next` performs the pending skip with `nth(n)` on first use, then delegates to `next`.
- `nth` combines pending skip and requested offset, with overflow handling via two `nth` calls.
- `count`, `last`, folds, and `try_fold` first exhaust the skipped prefix.
- Double-ended methods use exact length to avoid returning skipped-prefix items from the back.
- `advance_by` updates both the underlying iterator and remaining skip count.
- Random-access lookup offsets indexes by `n` and drops skipped side-effecting items when index zero is accessed.

## Dependencies
- Uses `unlikely`, `try_get_unchecked`, trusted random-access traits, `TrustedLen`, `Try`, `ControlFlow`, `NonZero`, and in-place traits.

## Integration points
- Re-exported as `Skip`.
- Created by `Iterator::skip`.
- Optimized collection and `zip`/`map` random-access paths can rely on its trusted random-access impl when the source supports it.

## Risks
- Arithmetic combining skip and requested indexes can overflow; the implementation has explicit fallback logic.
- Reverse iteration requires `ExactSizeIterator`; an incorrect source length would expose skipped elements or drop too much.
- Random-access side-effect handling must drop skipped elements exactly once before yielding indexed elements.
- `TrustedLen` is restricted to `TrustedRandomAccess` sources because shortening needs exact finite upper bounds.

## Test/build signals
- Tests should cover large skip counts, overflow-adjacent `nth`, reverse traversal, `advance_by`, size hints, side-effecting random-access adapters, and exact-size length.
- Build signals include trusted marker trait bounds and unsafe random-access contracts.
