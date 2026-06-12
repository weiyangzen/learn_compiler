# Research: sources/musl/src/malloc/lite_malloc.c

## Purpose
This file implements a tiny early allocator used before the full malloc implementation is ready or in constrained internal contexts. It uses monotonic allocation from mapped memory and intentionally does not provide general free semantics.

## Important APIs/data structures
Functions: traverses_stack_p. Tables/arrays: lock. Macros/constants: ALIGN.

## Control flow
The wrapper validates public API arguments and delegates to the selected allocator implementation. Error paths return NULL or errno-style codes consistently with the C/POSIX allocation contract. Key branches cover overflow/underflow paths, alignment validation, thread or process locking, mmap/brk memory mapping, weak aliases.

## Dependencies
Includes: <stdlib.h>, <stdint.h>, <limits.h>, <errno.h>, <sys/mman.h>, "libc.h", "lock.h", "syscall.h", "fork_impl.h". Notable external calls/macros visible in the file include malloc, mmap, brk.

## Integration points
Integration is at the public allocator ABI boundary and the internal libc allocation boundary. These files bridge standard malloc-family calls, errno conventions, and allocator replacement semantics. Weak aliases present: __simple_malloc, __libc_malloc_impl; default_malloc, malloc.

## Risks
Allocator metadata invariants are security- and correctness-critical; slot masks, chunk sizes, and alignment headers must stay synchronized across malloc/free/realloc paths. Mapping and heap-growth paths must handle failure atomically to avoid leaks, stale metadata, or returning overlapping storage. Lock ordering and atomic mask updates are concurrency-sensitive. Errno values are part of the observable API behavior.

## Test/build signals
Build signals: compile in the selected allocator configuration without duplicate public malloc-family symbols. Test signals: allocation/free/realloc stress tests, alignment checks, overflow checks, calloc zeroing checks, and sanitizer-style heap corruption probes should pass.
