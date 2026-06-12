# Research: sources/rust/library/core/src/slice/iter.rs

## Purpose
This file defines the iterator family for `[T]` and `&mut [T]`: base element iterators, splitting iterators, fixed-size window and chunk iterators, reverse chunk iterators, and grouping iterators. It is the main implementation layer behind most slice traversal APIs in `core`.

## Important APIs/data structures
- `IntoIterator` for `&[T]` and `&mut [T]` returns `Iter<'a, T>` and `IterMut<'a, T>`.
- `Iter<'a, T>` stores `ptr: NonNull<T>`, `end_or_len: *const T`, and `PhantomData<&'a T>`; `IterMut<'a, T>` mirrors it with mutable pointer metadata and `PhantomData<&'a mut T>`.
- Base iterator behavior is generated through the sibling `macros` module via `iterator!`, with special zero-sized-type handling where `end_or_len` encodes length.
- Split iterators include `Split`, `SplitInclusive`, `SplitMut`, `SplitInclusiveMut`, `RSplit`, `RSplitMut`, `SplitN`, `RSplitN`, `SplitNMut`, and `RSplitNMut`, plus helper trait `SplitIter` and adapter `GenericSplitN<I>`.
- Window/chunk iterators include `Windows`, `Chunks`, `ChunksMut`, `ChunksExact`, `ChunksExactMut`, `ArrayWindows<'a, T, const N>`, `RChunks`, `RChunksMut`, `RChunksExact`, and `RChunksExactMut`.
- Grouping iterators `ChunkBy` and `ChunkByMut` yield adjacent runs while a binary predicate holds.
- Many iterators implement `Iterator`, `DoubleEndedIterator`, `ExactSizeIterator`, `FusedIterator`, `TrustedLen`, `TrustedRandomAccess`, and `TrustedRandomAccessNoCoerce`; mutable chunk iterators also provide `Send`/`Sync` bounds.

## Control flow
`Iter` and `IterMut` are constructed from a slice pointer plus length. For non-ZSTs the end field is a past-the-end pointer; for ZSTs it stores a provenance-free length marker. Macro-generated methods advance from the front or back, compute length, expose `as_slice`, and support unchecked random access while preserving the ZST distinction.

Splitting iterators maintain the unconsumed slice and a predicate. `Split::next` searches with `position`, returns the prefix before a match, and advances past the separator; `next_back` mirrors this with `rposition`. Inclusive variants include the matched element in the yielded chunk. Mutable split variants use `mem::take` and `split_at_mut` so each yielded `&mut [T]` is disjoint from the stored remainder. Reverse split wrappers simply swap `next` and `next_back` over the underlying split iterator. `GenericSplitN` decrements a count and returns the whole remaining slice through `finish()` when only one item remains.

`Windows` keeps the remaining slice and a nonzero window size; it yields overlapping `&[T]` slices, moving one element at a time from the front or back. `Chunks` and `ChunksMut` yield non-overlapping groups of up to `chunk_size`, while `ChunksExact` and `ChunksExactMut` pre-split and retain a remainder that is never yielded. Reverse chunk variants perform the same logic from the end of the slice. `ArrayWindows` returns `&[T; N]` windows with const-generic size and asserts `N != 0`.

Mutable chunk iterators often store raw `*mut [T]` instead of a full `&mut [T]` so unchecked random access can yield mutable subslices without retaining an aliasing mutable borrow of the entire original slice. They update the raw slice to the unconsumed head/tail after every split.

`ChunkBy` and `ChunkByMut` scan adjacent pairs with `.windows(2)`, grow a run while the predicate returns true, split at the run boundary, and update the stored remainder. Their double-ended versions scan from the back.

## Dependencies
- Imports sibling `slice/iter/macros.rs` for shared base iterator machinery.
- Uses sibling `from_raw_parts` and `from_raw_parts_mut` to construct slice references from raw pointers in unchecked paths.
- Uses `crate::iter::{FusedIterator, TrustedLen, TrustedRandomAccess, TrustedRandomAccessNoCoerce}` for iterator trait contracts and optimizer hooks.
- Uses `crate::ptr::{NonNull, without_provenance, without_provenance_mut}` for pointer storage and ZST length encoding.
- Uses `crate::mem`, `crate::mem::SizedTypeProperties`, `crate::num::NonZero`, `crate::hint::assert_unchecked`, `crate::{cmp, fmt}`, and `PhantomData`.

## Integration points
- This file backs high-level slice methods such as `iter`, `iter_mut`, `split*`, `rsplit*`, `splitn*`, `windows`, `chunks*`, `chunks_exact*`, `array_windows`, `rchunks*`, and `chunk_by*`.
- `super::Iter<'a, u8>` is used by `slice/ascii.rs` for `EscapeAscii`.
- `TrustedLen` and `TrustedRandomAccess` make these iterators important to optimized collection, zip, and internal iterator consumers.
- `AsRef<[T]>`, `as_slice`, `as_mut_slice`, `into_slice`, `remainder`, and `into_remainder` expose iterator state back as slices for caller inspection or reuse.
- The negative impl `impl<T> !Iterator for [T] {}` preserves intended trait behavior for slices themselves while references produce iterators.

## Risks
- Unsafe pointer arithmetic and raw-slice reconstruction are pervasive; bugs can cause aliasing violations, out-of-bounds references, or incorrect lifetimes.
- ZST handling is subtle because pointer movement and length tracking use different representations from ordinary element types.
- Mutable iterators must guarantee that every yielded `&mut T` or `&mut [T]` is unique and non-overlapping, including unchecked random-access paths.
- Chunk and window constructors rely on upstream invariants such as nonzero sizes; internal methods divide by or subtract chunk sizes freely after construction.
- `TrustedLen` and `TrustedRandomAccess` are unsafe contracts consumed by optimizer-sensitive iterator code; incorrect `size_hint`, `len`, or unchecked indexing can become memory unsafety elsewhere.
- Several code paths use `checked_mul`, `checked_sub`, saturating arithmetic, or deliberate empty-slice assignment to avoid overflow and keep exhausted iterators fused; these boundary cases are easy to regress.

## Test/build signals
- The file contains extensive rustdoc examples for iterator behavior and state-inspection methods.
- Expected coverage should include empty slices, single-element slices, ZST slices, mutable aliasing behavior, front/back/nth/nth_back/last interactions, exact-size lengths, and remainder handling.
- `TrustedLen`/`TrustedRandomAccess` impls require tests that compare optimized random-access iteration with ordinary iteration.
- Const-generic `ArrayWindows` and reverse/exact chunk variants need boundary tests for `N`/chunk size, remainders, and double-ended traversal.
- No local test module appears; this file is exercised indirectly by broad standard library iterator, slice, Miri, rustdoc, and codegen tests.
