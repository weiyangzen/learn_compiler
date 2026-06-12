# Research: sources/valgrind/memcheck/tests/pointer-trace.c

## Purpose

`pointer-trace.c` checks that Memcheck leak checking can scan suspicious pointer-like values without crashing on unreadable, write-only, SIGBUS-prone, or unmapped memory regions.

## Important APIs and Data Structures

The program uses a volatile `char **ptrs` array filled with synthetic addresses, several `mmap` regions, a zero-length file mapping, and client requests `VALGRIND_MAKE_MEM_DEFINED` and `VALGRIND_DO_LEAK_CHECK`. `tests/sys_mman.h` supplies mmap constants portably.

## Control Flow

`main` computes address-space stepping parameters, allocates a large pointer array, fills it with page-spaced candidate pointers, maps multiple trap regions, lies to Memcheck about an unmapped range being defined, triggers a leak check, frees the pointer array, and finally leaks 1000 bytes deliberately.

## Dependencies

It depends on `stdio`, `stdlib`, `fcntl`, `unistd`, `memcheck/memcheck.h`, and `tests/sys_mman.h`. It also depends on POSIX `open`, `unlink`, `mmap`, and `munmap`.

## Integration Points

The file integrates with Memcheck's leak-check pointer tracer and addressability checks for candidate interior pointers. It is a robustness test rather than a normal application memory test.

## Risks

The 64-bit path intentionally does not cover the full address space; it preserves comparable output rather than exhaustive trap coverage. Host mmap behavior and `MAP_NORESERVE` support can affect trap setup.

## Test and Build Signals

The important signal is that `VALGRIND_DO_LEAK_CHECK` completes and the final deliberate leak remains reportable. Trap setup failures may print `perror` messages but should not cause Valgrind crashes.
