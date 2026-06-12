# Research: sources/rust/library/core/src/iter/adapters/enumerate.rs

## Purpose
Implements `Enumerate<I>`, the adapter behind `Iterator::enumerate`, yielding `(usize, item)` pairs while tracking how many elements have been consumed from the front.

## Important APIs/data structures
- `Enumerate<I> { iter, count }` stores the wrapped iterator and next front index.
- `next_index` is an unstable accessor for the current front count.
- Implements `Iterator`, `DoubleEndedIterator`, `ExactSizeIterator`, `FusedIterator`, `TrustedFused`, `TrustedLen`, `TrustedRandomAccess`, `TrustedRandomAccessNoCoerce`, `SourceIter`, `InPlaceIterable`, and `Default`.

## Control flow
- `next` pulls one item, emits the current `count`, then increments it.
- `nth` delegates to `iter.nth(n)`, computes `count + n`, then advances `count` past the returned item.
- `try_fold` and `fold` wrap the downstream fold closure with an index-producing closure.
- Reverse iteration computes indices from `count + iter.len()` and does not alter `count` when consuming from the back.
- Random-access retrieval returns `(count + idx, inner[idx])`.

## Dependencies
- Uses `try_get_unchecked` and trusted random-access traits from `zip.rs`.
- Uses core iterator marker traits plus `NonZero` and `Try`.

## Integration points
- Re-exported through `adapters/mod.rs` and `iter/mod.rs`.
- Used by `Iterator::enumerate` and by in-place collection pipelines through `SourceIter`/`InPlaceIterable`.
- The trusted random-access implementation composes with other optimized adapters such as `map`, `skip`, and `zip`.

## Risks
- Index arithmetic can overflow when more than `usize::MAX` elements are enumerated; the file documents panic or wrong-result behavior depending on overflow checks.
- Reverse indices rely on `ExactSizeIterator`'s promise that remaining length fits in `usize`.
- Unsafe random-access and in-place forwarding depend on the wrapped iterator satisfying its marker-trait contracts.

## Test/build signals
- Doctests cover `next_index` and `Default`.
- Build signals include stable/unstable feature attributes and marker trait bounds; failures would usually appear as iterator trait conformance, overflow-check, or unsafe-contract regressions in core iterator tests.
