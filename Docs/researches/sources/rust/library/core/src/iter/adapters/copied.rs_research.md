# Research: sources/rust/library/core/src/iter/adapters/copied.rs

## Purpose
This file implements `Copied<I>`, the iterator adapter behind `Iterator::copied`, converting an iterator of references into copied values for `T: Copy`. It also contains a specialized `next_chunk` path for slice iterators.

## Important APIs/data structures
`Copied<I>` stores `it: I`, has a crate-visible `new`, and exposes hidden unstable `into_inner`. It implements `Iterator`, `DoubleEndedIterator`, `ExactSizeIterator`, `FusedIterator`, unsafe `TrustedRandomAccess`, unsafe `TrustedRandomAccessNoCoerce`, unsafe `TrustedLen`, `Default`, `SourceIter`, and `InPlaceIterable`. Helper functions `copy_fold` and `copy_try_fold` adapt functions from value items to reference items. `SpecNextChunk` specializes `next_chunk` for `slice::Iter`.

## Control flow
Basic iteration delegates to the inner iterator and calls `.copied()`. Folding forwards to the inner fold using copy adapters. `nth`, `last`, `count`, and advance methods forward directly where possible. The default `SpecNextChunk` calls `array::iter_next_chunk` on a copied adapter; the slice specialization copies raw contiguous memory into a `MaybeUninit` array, handles zero-sized types separately, advances by the copied count, and returns either a full array or an `array::IntoIter` remainder.

## Dependencies
The file depends on `try_get_unchecked`, iterator marker traits, `MaybeUninit`, `SizedTypeProperties`, `NonZero`, `Try`, `array`, and `ptr::copy_nonoverlapping`. It relies on specialization and unsafe iterator marker contracts for performance.

## Integration points
`Iterator::copied` constructs this adapter. Slice iterators get a faster chunking path, and collection pipelines can use trusted length, random access, source iteration, and in-place iteration metadata inherited from the inner iterator.

## Risks
The slice `next_chunk` specialization is unsafe-heavy: it must advance exactly the number of copied elements, initialize only the returned range, handle ZSTs without reading memory, and avoid reading beyond the slice. `TrustedRandomAccessNoCoerce::MAY_HAVE_SIDE_EFFECT` inherits from the inner iterator because copying itself has no side effects. Unsound upstream marker implementations can make unchecked indexing invalid.

## Test/build signals
Tests should cover normal copying, reverse iteration, `nth`/`last`/`count`, exact-size and fused behavior, `into_inner`, `next_chunk` with enough and insufficient slice length, ZST slice chunks, panic-free partial initialization, and optimized consumers that use trusted random access.
