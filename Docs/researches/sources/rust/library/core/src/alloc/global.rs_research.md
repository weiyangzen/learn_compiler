# Research: sources/rust/library/core/src/alloc/global.rs

## Purpose
This file defines the unsafe `GlobalAlloc` trait used by `#[global_allocator]` implementations. It documents the global allocator contract and supplies default zeroing and reallocation behavior.

## Important APIs/Data Structures
`pub unsafe trait GlobalAlloc` requires `alloc` and `dealloc`. It provides default `alloc_zeroed` and `realloc`. All methods use `Layout` and raw `*mut u8` pointers. The file imports `cmp` and `ptr` for default implementations.

## Control Flow
`alloc_zeroed` calls `alloc`, then writes zero bytes when allocation succeeds. `realloc` constructs a new layout with `from_size_alignment_unchecked`, allocates it, copies `min(old_size, new_size)` bytes, deallocates the old block, and returns the new pointer or null on failure.

## Dependencies
It depends on `crate::alloc::Layout`, `crate::ptr`, and `crate::cmp`. The trait is consumed by `std` allocation plumbing and user-defined global allocators.

## Integration Points
`alloc/mod.rs` re-exports `GlobalAlloc`. The `#[global_allocator]` attribute relies on implementors of this trait. The docs explicitly warn about optimizer assumptions and allocator re-entrance.

## Risks
The trait is unsafe because invalid layouts, unwinding, double frees, wrong deallocation layouts, or reliance on allocation side effects can cause unsoundness. Default `realloc` assumes caller-provided layout and size preconditions.

## Test/Build Signals
There are no local tests. Signals are standard library allocation tests, doctest compilation of examples where applicable, and compiler support for `#[global_allocator]`.
