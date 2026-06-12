# Research: sources/rust/library/stdarch/examples/wasm.rs

## Purpose

This file implements a minimal page allocator for wasm32 using WebAssembly memory intrinsics. It exports allocation, free, and memory-usage functions with C ABI/no-mangle names for external wasm hosts.

## Important APIs/Data Structures

- `static mut HEAD: *mut *mut u8` is the free-list head. Freed pages store the next pointer in the page itself.
- `page_alloc` returns a page pointer, reusing the free list first and growing linear memory if the free list is empty.
- `page_free` pushes a page pointer onto the free list.
- `memory_used` reports current linear-memory size in bytes.
- `page_size` returns the wasm page size, 64 KiB.
- Imported wasm intrinsics include `memory_grow` and `memory_size` from `core_arch::arch::wasm32`.

## Control Flow

`page_alloc` checks whether `HEAD` is non-null. If so, it pops the first free page and returns it. Otherwise it calls `memory_grow(0, 1)` to add one page to memory index 0. If growth fails, it returns null; otherwise it converts the old page count returned by `memory_grow` into a byte pointer by multiplying by `page_size`.

`page_free` casts the page to storage for a next pointer, writes the current `HEAD` into that page, and updates `HEAD` to the freed page. `memory_used` multiplies the current page count by the constant page size.

## Dependencies

- Compiles only under `#![cfg(target_arch = "wasm32")]`.
- Depends on `core_arch::arch::wasm32::*` for memory-size and memory-growth intrinsics.
- Uses `std::ptr::null_mut` for allocation failure.
- Exported symbols depend on `#[unsafe(no_mangle)]` and `extern "C"`.

## Integration Points

- Registered as a `cdylib` example named `wasm` in `examples/Cargo.toml`.
- Intended to be called by an embedding host or wasm runtime through exported symbols `page_alloc`, `page_free`, and `memory_used`.
- Demonstrates direct use of wasm memory intrinsics from the stdarch examples crate.

## Risks

- The allocator is not thread-safe or reentrant because `HEAD` is mutable global state with no synchronization.
- `page_free` does not validate page alignment, ownership, double-free, or null input; invalid frees can corrupt the free list.
- Freed pages must be at least pointer-sized and writable, which is true for real wasm pages but not checked.
- Pointer arithmetic casts through `u32`, which matches wasm32 addressing but would be unsuitable for non-wasm32 targets.
- Memory index is hard-coded to `0`; multi-memory configurations are not represented.

## Test/Build Signals

- There are no local tests in this file.
- Build signal is successful wasm32 compilation as the `wasm` cdylib example.
- Runtime behavior can be checked by calling `page_alloc`, `page_free`, and `memory_used` from a wasm host and observing page reuse and memory growth.
- Non-wasm targets do not compile this source because of the crate-level `cfg`.
