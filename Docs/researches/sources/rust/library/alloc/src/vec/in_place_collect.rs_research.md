# Research: sources/rust/library/alloc/src/vec/in_place_collect.rs

## Purpose

`vec/in_place_collect.rs` implements the specialization that collects certain owning iterator pipelines back into a `Vec` by reusing the original allocation. It targets pipelines such as `vec.into_iter().map(...).filter_map(...).collect::<Vec<_>>()` when iterator traits prove that reads free enough storage for writes.

## Important APIs/Data Structures

- `in_place_collectible<DEST, SRC>` is a const predicate checking non-ZST types, equal alignment, and merge/expand size constraints from `InPlaceIterable`.
- `needs_realloc<SRC, DEST>` checks whether the reused allocation layout must be shrunk to fit the destination vector capacity.
- `InPlaceCollect` is a specialization helper combining `SourceIter<Source: AsVecIntoIter>` with `InPlaceIterable`.
- `SpecFromIter<T, I> for Vec<T>` chooses either `from_iter_in_place` or the normal nested collection path.
- `from_iter_in_place` performs the allocation reuse, collection, drop cleanup, optional shrink, and final `Vec::from_parts`.
- `InPlaceDrop<T>` and `InPlaceDstDataSrcBufDrop` from `in_place_drop.rs` protect initialized destination elements and source allocation during panics.
- `SpecInPlaceCollect` has a default `try_fold` implementation and a `TrustedRandomAccessNoCoerce` implementation that can write by index.
- `AsVecIntoIter` is an unsafe internal trait exposing a backing `vec::IntoIter`.

## Control Flow

The specialized `SpecFromIter` impl selects at const-eval time. If layout and iterator step constraints are unsuitable, it delegates to `SpecFromIterNested`.

The in-place path extracts the source buffer pointer, read pointer, source capacity, destination buffer pointer, source end, and derived destination capacity from the backing `IntoIter`. It then calls `SpecInPlaceCollect::collect_in_place`, which writes results into the start of the same allocation and returns the number of initialized destination elements.

After collection, debug assertions verify that the source buffer did not change and, where observable, that the write pointer did not overtake the read pointer. A destination/source guard is installed, the source iterator forgets the allocation and drops any remaining source items, the allocation is shrunk if layout bytes do not match, the guard is forgotten, and a new `Vec<T>` is assembled from the reused buffer.

The default collection loop threads an `InPlaceDrop` guard through `try_fold`; the trusted-random-access loop reads by unchecked index and manually advances the drop guard after each write.

## Dependencies

- `super::{Vec, SpecFromIter, SpecFromIterNested, InPlaceDrop, InPlaceDstDataSrcBufDrop}` connects this specialization to vector collection internals.
- `super::IntoIter` is the only vector source currently exposed through `AsVecIntoIter`.
- `core::iter::{InPlaceIterable, SourceIter, TrustedRandomAccessNoCoerce}` supplies the unsafe iterator contracts.
- `crate::alloc::{Global, handle_alloc_error}` and `core::alloc::{Allocator, Layout}` handle shrinking reused allocations.

## Integration Points

- `vec/into_iter.rs` implements `InPlaceIterable`, `SourceIter`, and `AsVecIntoIter` so consumed vectors can be recycled.
- Other collections may benefit indirectly when their owning iterator exposes a vector `IntoIter` through `AsVecIntoIter`.
- Iterator adapters must correctly implement `SourceIter` and `InPlaceIterable` for this specialization to be selected safely.
- `Vec::from_iter` dispatch depends on specialization and const branch selection in this file.

## Risks

- This is an unsafe cooperative protocol across multiple iterator adapters; a wrong `InPlaceIterable` or `SourceIter` implementation can cause writes to clobber unread source values.
- Layout reuse must obey allocator contracts. Equal alignment and byte-capacity calculations are essential, and `shrink` failure aborts through `handle_alloc_error`.
- Panic safety is split between destination guards and `IntoIter::forget_allocation_drop_remaining`; changing the order can double-free, double-drop, or leak.
- ZSTs are excluded because there is no allocation to save and pointer arithmetic would be harder to reason about.
- The trusted-random-access specialization relies on `TrustedRandomAccessNoCoerce` being implemented only when unchecked reads do not create destructor obligations that the unadvanced source pointer would later mishandle.

## Test/Build Signals

- Module documentation names `Vec` benchmarks as examples but the file itself has no test module.
- Debug assertions check source-buffer stability, write-before-read constraints, nonzero shrink capacities, matching layout byte sizes, and write bounds.
- Useful validation includes optimized and debug builds, panic-in-drop tests, iterator adapter combinations (`map`, `filter_map`, `enumerate`, array flattening/chunking), allocator shrink paths, and Miri runs for aliasing/provenance.
