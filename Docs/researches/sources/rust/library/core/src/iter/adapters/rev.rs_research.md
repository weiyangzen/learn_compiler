# Research: sources/rust/library/core/src/iter/adapters/rev.rs

## Purpose
Implements `Rev<I>`, the adapter behind `Iterator::rev`, reversing the direction of a double-ended iterator.

## Important APIs/data structures
- `Rev<T> { iter }` wraps the underlying iterator.
- Unstable `into_inner` returns the remaining inner iterator.
- Implements `Iterator`, `DoubleEndedIterator`, `ExactSizeIterator`, `FusedIterator`, `TrustedLen`, and `Default`.

## Control flow
- Forward `next`, `nth`, `advance_by`, `try_fold`, `fold`, and `find` delegate to the source's back-facing methods.
- Reverse `next_back`, `nth_back`, `advance_back_by`, `try_rfold`, `rfold`, and `rfind` delegate to the source's front-facing methods.
- Size and length information forwards unchanged.

## Dependencies
- Uses `DoubleEndedIterator` behavior through trait bounds, plus `Try`, `NonZero`, `FusedIterator`, and `TrustedLen`.

## Integration points
- Re-exported as `Rev`.
- Created by `Iterator::rev`.
- Commonly composes with adapters such as `map`, `enumerate`, `take`, and `zip` that implement `DoubleEndedIterator`.

## Risks
- All directional methods must be paired correctly; a swapped fold/find method would silently change side-effect order.
- `TrustedLen` is only sound when the wrapped double-ended iterator is trusted length.
- `into_inner` exposes the remaining original-direction state after partial reverse iteration.

## Test/build signals
- Tests should cover next/next_back symmetry, nth/advance direction inversion, folds, find/rfind, default empty iterators, and `into_inner`.
- Build signal includes stable and unstable feature gates.
