# Research: sources/rust/src/tools/rust-analyzer/crates/intern/src/intern_slice.rs

## Purpose
This file implements GC-mode interning for slices with optional headers. It is optimized as a single `ThinArc` allocation with a thin pointer, rather than interning a tuple containing a boxed slice.

## Important APIs and Data Structures
`InternedSlice<T>` owns a `ThinArc<T::Header, T::SliceType>`. `InternedSliceRef<'a, T>` is a copyable raw-pointer reference to the same allocation. `InternSliceStorage<T>` lazily initializes a global `DashMap<ThinArc<...>, ()>`. `SliceInternable` defines `Header`, `SliceType`, `USE_GC`, and storage. The `impl_slice_internable!` macro declares tag types and storage.

## Control Flow
`from_header_and_slice` hashes the header/slice pair, locks the selected DashMap shard, finds or inserts a `ThinArc::from_header_and_slice`, and returns an `InternedSliceRef` pointing at the stored allocation. Owned and reference handles compare and hash by pointer identity. `InternedSliceRef` reconstructs a `ManuallyDrop<ThinArc>` from its raw pointer for deref, cloning, strong-count checks, and raw access without decrementing the count.

## Dependencies
The module depends on `triomphe::{ThinArc, HeaderSlice, HeaderWithLength}`, DashMap raw shard access, `hashbrown::RawTable`, `rustc_hash::FxBuildHasher`, and low-level pointer APIs. It integrates with the crate's GC through `SliceInternable` and `InternedSliceRef` methods.

## Integration Points
Slice interning is currently GC-only, enforced by const assertions. Downstream users define tag types with `impl_slice_internable!` and then call `InternedSlice::from_header_and_slice`. The GC visitor API in `gc.rs` can inspect both headers and slice elements.

## Risks
`InternedSliceRef` is implemented with raw pointers because there is no borrowed ThinArc type; its invariant that the pointer came from a valid `ThinArc` is critical. `decrement_refcount`, lifetime changes, and raw reconstruction can cause use-after-free if GC preconditions are violated. Initial map capacity divides by `size_of::<SliceType>()`, so zero-sized slice element types would be problematic if allowed.

## Test/Build Signals
Behavior is covered indirectly through intern/GC tests and compile-time trait bounds. Useful validation includes deduplication of identical header/slice pairs, pointer equality, strong-count behavior, and GC sweep retention of marked slices.
