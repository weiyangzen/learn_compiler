# Research: sources/rust/library/std/src/sys/alloc/solid.rs

## Purpose
Implements `System` allocation for SOLID ASP3 using libc allocation functions with fallback for over-aligned reallocation.

## Important APIs/Data Structures
Implements `alloc`, `dealloc`, and `realloc` for `System`. `alloc` chooses `malloc` for layouts at or below `MIN_ALIGN` when alignment does not exceed size, otherwise `memalign`. `realloc` uses libc `realloc` only when the new size can preserve alignment, otherwise `realloc_fallback`.

## Control Flow
Allocation checks layout alignment against `MIN_ALIGN` and size. Deallocation always calls `free`. Reallocation either calls native `realloc` or performs allocate-copy-free fallback.

## Dependencies
Depends on `libc`, `MIN_ALIGN`, `realloc_fallback`, and Rust allocation traits.

## Integration Points
Selected by `sys/alloc/mod.rs` for `target_os = "solid_asp3"`. It matches the SOLID environment and env shims that also use libc-like calls.

## Risks
`memalign` behavior and libc realloc alignment constraints are central. A wrong fast-path condition could return under-aligned memory after resize.

## Test/Build Signals
Build signal is SOLID target cfg. Tests should allocate over-aligned layouts and exercise realloc fallback paths.
