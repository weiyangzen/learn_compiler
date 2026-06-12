# Research: sources/rust/library/core/src/iter/adapters/filter_map.rs

## Purpose
Implements `FilterMap<I, F>`, the adapter behind `Iterator::filter_map`, transforming each source item into `Option<B>` and yielding only `Some` payloads.

## Important APIs/data structures
- `FilterMap<I, F> { iter, f }` stores the source and mapping/filtering closure.
- `filter_map_fold` and `filter_map_try_fold` adapt folds over `I::Item` into folds over produced `B`.
- `next_chunk` uses a guarded `[MaybeUninit<B>; N]` buffer and copies `Option<B>::Some.0` payloads into it.
- Implements `Iterator`, `DoubleEndedIterator`, `FusedIterator`, `TrustedFused`, `SourceIter`, and `InPlaceIterable`.

## Control flow
- `next` delegates to `iter.find_map(&mut f)`.
- `next_chunk` scans the source with `try_for_each` until `N` mapped values are produced or the source ends; a drop guard cleans initialized payloads on unwind.
- `next_back` uses `try_rfold` to find the first mapped value from the back.
- Fold variants skip `None` values and forward `Some` values.

## Dependencies
- Uses `ManuallyDrop`, `MaybeUninit`, raw pointer copying, `ControlFlow`, `Try`, and core array helpers.
- Depends on `SourceIter`, `InPlaceIterable`, and fused iterator marker traits.

## Integration points
- Re-exported as `FilterMap`.
- Included in `flatten.rs`'s `OneShot` propagation because it cannot increase item count.
- Used by `Iterator::filter_map` and double-ended pipelines when the source is double-ended.

## Risks
- The `next_chunk` payload-copy path depends on `Option<B>` layout assumptions expressed through `offset_of!(Option<B>, Some.0)` and careful `forget`/drop-guard behavior.
- Closure side effects and panics must leave the partially initialized array safe to drop.
- Lower size hint is always zero, so callers must not infer accepted item counts from the source lower bound.

## Test/build signals
- Iterator tests should cover `filter_map`, reverse traversal, chunk extraction, panic/drop behavior, and folded short-circuiting.
- Build relies on unstable internal layout and specialization-capable core compiler support.
