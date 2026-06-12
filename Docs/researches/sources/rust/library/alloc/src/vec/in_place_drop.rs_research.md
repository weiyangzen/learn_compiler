# Research: sources/rust/library/alloc/src/vec/in_place_drop.rs

## Purpose

`vec/in_place_drop.rs` defines panic-safety guards used by in-place vector collection. They drop partially written destination elements and, when necessary, free the original source allocation that is being reused.

## Important APIs/Data Structures

- `InPlaceDrop<T>` stores `inner`, the start of the destination buffer, and `dst`, the next write position.
- `InPlaceDrop::len` computes the number of initialized destination elements from pointer distance.
- `Drop for InPlaceDrop<T>` drops the initialized destination slice `inner..dst`.
- `InPlaceDstDataSrcBufDrop<Src, Dest>` stores the destination pointer, initialized length, original source capacity, and source type marker.
- `Drop for InPlaceDstDataSrcBufDrop` reconstructs `RawVec<Src>` from the same allocation and drops the initialized destination slice.

## Control Flow

During in-place collection, `InPlaceDrop` is advanced only after each successful `ptr::write`. If collection panics before it is forgotten, its destructor drops exactly the destination elements that were initialized.

After collection succeeds but before allocation shrink/final `Vec` construction, `InPlaceDstDataSrcBufDrop` temporarily owns both the destination items and the original source allocation. If dropping remaining source items or shrinking panics/aborts before the final vector is built, this guard drops destination elements and lets the reconstructed `RawVec<Src>` deallocate the original buffer.

## Dependencies

- `core::ptr::{drop_in_place, slice_from_raw_parts_mut}` performs slice destruction from raw pointers.
- `core::ptr::NonNull` stores the allocation pointer.
- `core::marker::PhantomData` records the source element type for `RawVec<Src>`.
- `crate::raw_vec::RawVec` and `crate::alloc::Global` free the reused allocation under its original source layout.

## Integration Points

- Used directly by `vec/in_place_collect.rs` for both the default `try_fold` path and the trusted-random-access path.
- Complements `IntoIter::forget_allocation_drop_remaining`, which drops source tail elements after the destination head has been produced.

## Risks

- Pointer distance in `InPlaceDrop::len` assumes `inner` and `dst` are in the same allocation and ordered correctly.
- `InPlaceDstDataSrcBufDrop` reconstructs `RawVec<Src>` from a pointer cast from `Dest`; this is valid only before any successful reallocation/shrink changes ownership.
- The guard order matters: allocation ownership must be established before destination drops that might panic.

## Test/Build Signals

- No local tests or debug assertions are present in this helper file.
- It should be validated indirectly through in-place collection tests with panicking mappers, panicking destructors for source and destination types, and layout-changing collection paths.
