# Research: sources/rust/library/stdarch/crates/core_arch/src/wasm32/memory.rs

## Purpose

This file exposes WebAssembly linear-memory size and grow intrinsics for wasm32. The functions wrap LLVM `memory.size` and `memory.grow` operations while preserving a const generic memory index for forward compatibility with possible multiple memories.

## Important APIs and Data Structures

- The `unsafe extern "unadjusted"` block declares `llvm.wasm.memory.grow` and `llvm.wasm.memory.size`.
- `memory_size<const MEM: u32>() -> usize` returns the current memory size in WebAssembly pages.
- `memory_grow<const MEM: u32>(delta: usize) -> usize` attempts to grow memory by `delta` pages and returns the previous size or `usize::MAX` on failure.
- Both public functions use `#[rustc_legacy_const_generics(0)]`, are stable since Rust 1.33.0 under `simd_wasm32`, and document the WebAssembly page size as 65536 bytes.
- Both functions enforce `MEM == 0` with `static_assert!`.

## Control Flow

`memory_size` performs a compile-time assertion that the memory index is zero, then calls `llvm_memory_size(MEM)` inside an unsafe block. `memory_grow` enters an unsafe block, asserts `MEM == 0`, and calls `llvm_memory_grow(MEM, delta)`. There are no loops, retries, or local error conversions beyond returning the raw LLVM intrinsic result.

## Dependencies

The file depends on LLVM wasm memory intrinsics, the `static_assert!` macro, Rust const generics, the legacy const generic call compatibility attribute, and, under tests, `stdarch_test::assert_instr`.

## Integration Points

`wasm32/mod.rs` imports this module as `mod memory` and publicly re-exports its functions as stable wasm32 intrinsics. The const `MEM` parameter is part of the public API surface even though this implementation only accepts memory index zero. These functions are low-level building blocks for code that needs to query or grow wasm linear memory without relying on higher-level runtime APIs.

## Risks

The public docs describe nonzero memory indices as aborting, while the code enforces `MEM == 0` through `static_assert!`; callers using a nonzero const should fail at compile time rather than reaching runtime behavior. `memory_grow` can fail and returns `usize::MAX`, so callers must not treat the result unconditionally as a valid old page count. Both wrappers assume the LLVM intrinsic signatures and page-count `usize` mapping match the target.

## Test and Build Signals

Under `cfg(test)`, `memory_size` must emit `memory.size` with `MEM = 0`, and `memory_grow` must emit `memory.grow` with `MEM = 0`. Build signals include successful resolution of the LLVM symbols, acceptance of `#[rustc_legacy_const_generics(0)]`, and compile-time rejection of unsupported memory indices via `static_assert!`.
