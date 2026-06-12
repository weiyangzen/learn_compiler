# Research: sources/rust/library/core/src/iter/adapters/fuse.rs

## Purpose
Implements `Fuse<I>`, the adapter behind `Iterator::fuse`, ensuring that once the wrapped iterator reports exhaustion, subsequent iteration yields `None`.

## Important APIs/data structures
- `Fuse<I> { iter: Option<I> }` stores `None` after exhaustion for non-fused sources.
- `FuseImpl` specialization trait provides default behavior and a faster path when `I: FusedIterator`.
- `and_then_or_clear` runs an operation on the inner iterator and clears it when the result is `None`.
- Implements forward, reverse, exact-size, fused, trusted fused, trusted length, trusted random-access, and default construction.

## Control flow
- Public iterator methods delegate to `FuseImpl`.
- The general implementation clears `iter` after `next`, `nth`, `find`, reverse methods, or full `try_fold`/`try_rfold` exhaustion.
- The `I: FusedIterator` specialization keeps the inner iterator in place and relies on its fused contract.
- `last`, `count`, `fold`, and `rfold` consume the inner iterator directly if it exists.

## Dependencies
- Uses `intrinsics::unreachable` for impossible random-access access after exhaustion.
- Depends on trusted marker traits, `Try`, `SourceIter`, and `try_get_unchecked`.

## Integration points
- Used directly by `Iterator::fuse`.
- `FlattenCompat` wraps its outer iterator in `Fuse`.
- Source extraction through `SourceIter` is only implemented when the inner source is also `TrustedFused`.

## Risks
- The specialized fused path must still tolerate `iter == None` because of variance and prior cleared states.
- Random-access forwarding assumes callers never ask for an item after exhaustion.
- `SourceIter` unwraps the inner iterator under a `TrustedFused` guarantee; an incorrect marker implementation upstream would be unsound.

## Test/build signals
- Tests should validate repeated `None`, non-fused iterators that resume, reverse fused behavior, exact-size behavior after exhaustion, and default construction.
- Specialization and trusted marker impls are core build signals.
