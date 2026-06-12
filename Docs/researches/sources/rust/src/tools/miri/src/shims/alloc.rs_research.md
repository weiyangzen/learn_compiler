# Research: sources/rust/src/tools/miri/src/shims/alloc.rs

## Purpose

`shims/alloc.rs` implements allocation-related helper behavior for Rust allocator shims and C allocation APIs. It computes malloc alignment, validates Rust allocation requests, handles special Rust allocator methods, and provides internal implementations for `malloc`, `posix_memalign`, `free`, `realloc`, and `aligned_alloc`.

## Important APIs/Data Structures

- `EvalContextExt::malloc_align` computes target-specific C malloc alignment guarantees.
- `check_rust_alloc_request` enforces Rust allocation preconditions.
- `rust_special_allocator_method` handles `Alloc`, `AllocZeroed`, `Dealloc`, and `Realloc` from rustc allocator shim metadata.
- C allocator helpers: `malloc`, `posix_memalign`, `free`, `realloc`, and `aligned_alloc`.
- Allocation kind distinctions use `MiriMemoryKind::Rust` and `MiriMemoryKind::C`.

## Control Flow

`malloc_align` derives a maximum fundamental alignment from target architecture and OS, caps small allocations by the previous power of two of the requested size, and returns one-byte alignment for zero-size C allocations.

Rust allocator methods validate shim signatures, read size/alignment operands, enforce nonzero size, maximum size, and power-of-two alignment, then allocate, deallocate, or reallocate with Rust memory kind and expected old layout where applicable. C allocation helpers follow C/POSIX semantics: `free(NULL)` is a no-op, `realloc(NULL, size)` acts like malloc, `realloc(ptr, 0)` is UB, `posix_memalign` returns `EINVAL` for bad alignments, and `aligned_alloc` returns null for unsupported alignment/size combinations.

## Dependencies

The file depends on rustc allocator metadata (`SpecialAllocatorMethod`), ABI signature checking, target architecture/OS enums, `Align`/`Size`, interpreter allocation APIs, scalar/pointer reads and writes, and libc constant lookup for `EINVAL`.

## Integration Points

`machine.rs` builds `allocator_shim_symbols` and foreign-item shims dispatch allocator symbols into these helpers. Memory hooks in `machine.rs` later validate matching allocation kinds on deallocation and report leaks. Platform C library shims call the C helper methods when emulating `malloc`-family functions.

## Risks

Alignment rules are target-specific and must stay in sync with std's allocator assumptions. Rust allocation invalid requests are UB, while C APIs often return error/null; mixing those policies would change user-visible behavior. `realloc` with size zero is treated as UB per the cited C direction. Unsupported target architectures bug out for malloc alignment. Old size/alignment checks for Rust deallocation rely on lower-level deallocation validation.

## Test/Build Signals

Tests should cover Rust global allocator methods, zero-size and overlarge Rust allocations, non-power-of-two alignment UB, C `malloc` alignment by target, `free(NULL)`, `posix_memalign` error returns, `aligned_alloc` null behavior, `realloc` grow/shrink/null/zero cases, and mismatched allocation-kind deallocation diagnostics.
