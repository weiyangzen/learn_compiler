# Research: sources/rust/library/core/src/iter/adapters/cloned.rs

## Purpose
This file implements `Cloned<I>`, the iterator adapter behind `Iterator::cloned`, converting an iterator of references into an iterator of cloned owned values.

## Important APIs/data structures
`Cloned<I>` stores the underlying iterator as `it: I`. It has a crate-visible const constructor `new`. `Iterator` is implemented for `I: Iterator<Item = &'a T>, T: Clone`, with `next`, `size_hint`, `try_fold`, `fold`, and trusted random access lookup. It also implements `DoubleEndedIterator`, `ExactSizeIterator`, `FusedIterator`, unsafe `TrustedRandomAccess`, unsafe `TrustedRandomAccessNoCoerce`, unsafe `TrustedLen`, `Default`, `SourceIter`, and `InPlaceIterable`.

## Control flow
`next` and `next_back` delegate to the inner iterator and call `.cloned()`. `try_fold` and `try_rfold` wrap the user's accumulator function with `clone_try_fold`, cloning each referenced element before forwarding. `fold`/`rfold` map `T::clone` over the inner iterator and use the inner fold direction. The unchecked random-access method fetches a reference through zip's unchecked helper and clones it.

## Dependencies
The file depends on `try_get_unchecked`, `SourceIter`, `TrustedRandomAccess`, `TrustedRandomAccessNoCoerce`, `FusedIterator`, `InPlaceIterable`, `TrustedLen`, `NonZero`, and `Try`. It relies on specialization-marker traits for optimizer-visible guarantees.

## Integration points
`Iterator::cloned` constructs this adapter. It participates in collection optimizations through trusted length and in-place iteration, and it preserves exact-size and double-ended behavior from reference iterators.

## Risks
`Clone` can have side effects or panic, so the trusted random access marker sets `MAY_HAVE_SIDE_EFFECT: true`. Any optimization must still preserve clone count and order. Unsafe marker implementations are sound only when the underlying iterator's corresponding marker contracts are sound.

## Test/build signals
Tests should verify clone counts/order, forward and reverse iteration, fold/try_fold short-circuiting, exact-size length, fused behavior, default empty iterator behavior, and random-access optimized consumers. Panic tests with side-effectful `Clone` are useful for preserving observable semantics.
