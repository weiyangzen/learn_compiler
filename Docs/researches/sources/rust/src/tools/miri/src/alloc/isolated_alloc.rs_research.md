# Research: sources/rust/src/tools/miri/src/alloc/isolated_alloc.rs

## Purpose

This Unix/native-lib allocator stores interpreted program memory on dedicated mmap pages, separate from Miri's own memory. That separation lets native library calls access interpreted memory through real host addresses without mixing it with interpreter internals.

## Important APIs/Data Structures

- `IsolatedAlloc` tracks `page_ptrs`, `page_infos`, `huge_ptrs`, and host `page_size`.
- `COMPRESSION_FACTOR = 4` means each bitset entry represents four bytes.
- `alloc`, `alloc_zeroed`, and `dealloc` mirror `std::alloc` unsafe allocator APIs.
- `normalized_layout` rounds small allocation size/alignment to bitset granularity.
- `huge_normalized_layout` computes mmap size plus alignment slack.
- `pages()` exposes managed page ranges for integration with native-lib tracing or registration.

## Control Flow

Allocation normalizes the layout, classifies it as huge or small, and either mmaps a dedicated large range or searches existing pages for a free aligned range. If no small page has space, it mmaps a new page and allocates from it. Deallocation normalizes the layout, finds the containing page or huge allocation, clears bitset entries, and unmaps a small page when it becomes empty.

## Dependencies

The allocator depends on Unix `libc::mmap`, `munmap`, and `sysconf(_SC_PAGESIZE)`, plus `rustc_index::bit_set::DenseBitSet`.

## Integration Points

`alloc_bytes.rs` uses `IsolatedAlloc` through `MiriAllocParams::Isolated`. `alloc/mod.rs` only exposes this implementation under `feature = "native-lib"` on Unix; otherwise a stub is compiled.

## Risks

The implementation is unsafe and relies on exact layout matching between allocation and deallocation. Bitset compression assumes normalized sizes are multiples of `COMPRESSION_FACTOR`. Huge allocation alignment is achieved by overallocating and returning an adjusted pointer, so deallocation must find and unmap the original mmap pointer. Immediate page unmapping when empty may cause threshold performance effects.

## Test/Build Signals

This file includes unit tests for zeroed small/huge allocations, repeated reuse, overlap checks, alignment, and leak cleanup. Build signals require Unix native-lib configuration; tests should run under the relevant feature set.
