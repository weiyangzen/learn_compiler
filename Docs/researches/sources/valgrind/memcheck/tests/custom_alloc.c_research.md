# Research: sources/valgrind/memcheck/tests/custom_alloc.c

## Purpose

`sources/valgrind/memcheck/tests/custom_alloc.c` implements a toy custom allocator to test Memcheck custom-block, redzone, free, and leak tracking. The source is 158 lines and is intentionally small or targeted so the expected Memcheck behavior is easy to isolate.

## Important APIs and Data Structures

includes #include <unistd.h>, #include "tests/sys_mman.h", #include <assert.h>, #include <stdlib.h>, #include "../memcheck.h"; macros SUPERBLOCK_SIZE, RZ; functions get_superblock, custom_alloc, custom_free, checkredzone, make_leak, main; notable calls/client APIs malloc, realloc, free, VALGRIND_, mmap, read, write. Source comments identify the intent as: ------------------------------------------------------------------------- / -------------------------------------------------------------------------.

## Control Flow

Control flow starts at `main`, allocates memory and then inspects, frees, corrupts, or intentionally misuses it, then uses Valgrind/Memcheck client requests to manipulate shadow state or query diagnostics, then invokes OS or libc syscalls whose parameters Memcheck should validate, and exits after the expected diagnostic or platform behavior has been produced.

## Dependencies

It depends on headers: #include <unistd.h>, #include "tests/sys_mman.h", #include <assert.h>, #include <stdlib.h>, #include "../memcheck.h".

## Integration Points

It integrates with Memcheck replacement allocators, syscall wrappers, client-request handling, stack unwinding, demangling, shadow-memory propagation, or platform filters according to the APIs it calls. The surrounding Valgrind test harness supplies compiler flags, runtime options, and expected-output comparison.

## Risks

Risks: allocator behavior and replacement-wrapper metadata must match the expected allocation family and block sizes; syscall errno, structure layout, and platform availability can vary; client-request arguments must describe the same bytes the later diagnostic relies on.

## Test and Build Signals

Build/test signals are successful compilation under the Valgrind testsuite, execution under Memcheck with the intended `.vgtest` options when present, and stderr/stdout matching the corresponding expected output after any listed filters. Meaningful failures are missing diagnostics, extra false positives, crashes inside Valgrind, or platform-gated compile failures.
