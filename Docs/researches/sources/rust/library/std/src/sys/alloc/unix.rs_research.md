# Research: sources/rust/library/std/src/sys/alloc/unix.rs

## Purpose
Implements the Unix-family `System` allocator using libc allocation routines.

## Important APIs/Data Structures
Provides `GlobalAlloc for System` backed by `malloc`, `calloc`, `free`, and `realloc`, with platform/alignment branches using `MIN_ALIGN` and `realloc_fallback` where required.

## Control Flow
The fast path uses native libc allocation for layouts whose alignment is within the platform guarantee. Over-aligned allocations use platform support such as `posix_memalign` or related APIs, and realloc may fall back to allocate-copy-free when native realloc cannot preserve alignment.

## Dependencies
Depends on `libc`, `MIN_ALIGN`, `realloc_fallback`, and Rust `Layout` invariants.

## Integration Points
Selected for Unix-family targets plus WASI/teeos/trusty through `sys/alloc/mod.rs` cfgs. It is the main allocator backend for most hosted targets.

## Risks
Every Unix variant has slightly different allocation APIs and alignment guarantees. Reallocating over-aligned blocks is especially risky because libc `realloc` may not preserve required alignment.

## Test/Build Signals
Build coverage across Unix targets is the key signal. Tests should include ordinary, zeroed, over-aligned, and realloc cases on representative libc variants.
