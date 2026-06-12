# Research: sources/rust/library/core/src/iter/adapters/filter.rs

## Purpose
Implements `Filter<I, P>`, the adapter behind `Iterator::filter`, retaining elements whose predicate returns `true`.

## Important APIs/data structures
- `Filter<I, P> { iter, predicate }`; `iter` is `pub(crate)` for string split adapters that expose remaining text.
- Helper closures `filter_fold` and `filter_try_fold` skip rejected elements during folded traversal.
- `next_chunk_dropless` is a specialized path for non-dropping items that fills a `MaybeUninit` array with accepted elements.
- Implements forward and reverse iteration plus `FusedIterator`, `TrustedFused`, `SourceIter`, and `InPlaceIterable`.
- `SpecAssumeCount` specializes `.filter(...).count()` for `TrustedLen` sources.

## Control flow
- `next` delegates to `iter.find(predicate)`.
- `next_chunk` selects between the generic array helper and `next_chunk_dropless` depending on `needs_drop`.
- `count` maps predicate results to `usize` and sums them, then uses `SpecAssumeCount` to assert count/upper-bound consistency when trusted.
- `try_fold`, `fold`, `try_rfold`, and `rfold` wrap the user fold so only accepted items are forwarded.

## Dependencies
- Uses `core::array`, `MaybeUninit`, `ControlFlow`, `Try`, `TrustedLen`, `SourceIter`, and in-place iteration markers.

## Integration points
- Re-exported as `Filter` from the iterator module.
- Participates in `flatten.rs`'s `OneShot` propagation because filtering cannot increase a one-shot iterator's length.
- Used in in-place collect paths through `SourceIter` and `InPlaceIterable`.

## Risks
- `next_chunk_dropless` writes every observed element at the current accepted index before updating completion state; its safety depends on non-dropping item types and careful initialized-range tracking.
- `count` relies on trusted upper bounds only for `TrustedLen`; misuse of `SpecAssumeCount` would become an optimization-soundness issue.
- Predicate side effects occur exactly when elements are inspected; changes to fold paths must preserve that ordering.

## Test/build signals
- Expected signals are core iterator tests for `filter`, `next_chunk`, double-ended filtering, `count`, and in-place collection.
- Unsafe blocks and specialization require compiler feature support in the core build.
