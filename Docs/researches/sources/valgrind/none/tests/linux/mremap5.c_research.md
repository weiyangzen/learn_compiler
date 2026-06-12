# Research: sources/valgrind/none/tests/linux/mremap5.c

## Purpose
This file tests growing a System V shared-memory mapping with `mremap()` using `MREMAP_MAYMOVE`. It complements the shrinking case by forcing a larger target size and allowing relocation.

## Important APIs/data structures
The important APIs are `shmget()`, `shmat()`, `mremap()`, `shmctl()`, and `assert()`. The mapping begins as a 100-page SysV shared memory segment and is remapped to 400 pages.

## Control flow
`main()` creates and attaches a private shared-memory segment, calls `mremap(addr, 100*4096, 400*4096, MREMAP_MAYMOVE)`, asserts success, marks the shared memory object for removal, and exits.

## Dependencies
The test depends on Linux `mremap()` and SysV shared memory. It assumes fixed 4096-byte page sizing in the requested lengths.

## Integration points
This file stresses Valgrind's segment growth and possible relocation logic for non-anonymous mappings. It also checks that the shared-memory object can still be removed after the remap.

## Risks
Kernel policy, IPC limits, or address-space pressure can make the growth fail. The file has no graceful fallback; failures abort through `assert()`.

## Test/build signals
Build requires SysV IPC headers and GNU mapping definitions. Runtime success is silent; a failed `shmget`, `shmat`, `mremap`, or `shmctl` produces assertion failure.
