# Research: sources/newlib-cygwin/newlib/libc/stdlib/mtrim.c

## Purpose

`mtrim.c` provides the public `malloc_trim()` wrapper for returning unused heap memory to the system when supported.

## Important APIs/Data Structures

- `malloc_trim(size_t pad)` attempts to release free top-of-heap memory while leaving `pad` bytes.

## Control Flow

The wrapper forwards to `_malloc_trim_r(_REENT, pad)` when global allocator APIs are enabled.

## Dependencies

`_ansi.h`, `reent.h`, `stdlib.h`, and `malloc.h` provide declarations and the reentrant trim API.

## Integration Points

This public entry point connects applications to the allocator core's heap-release logic, which in turn depends on platform `sbrk`/`_sbrk_r` behavior.

## Risks

- Trimming effectiveness depends on free space being at the heap top and on the platform supporting negative `sbrk`.
- Concurrent allocator activity must be protected by the malloc lock in the reentrant core.

## Test/Build Signals

Tests should allocate and free large top chunks, call `malloc_trim()` with several pad values, observe program break changes where possible, and cover unsupported trim platforms returning failure.
