# Research: sources/valgrind/memcheck/tests/addressable.c

## Purpose
Exercises Memcheck addressability and definedness tracking across `mmap`, `munmap`, `mprotect`, remapping, and client requests.

## Important APIs/Data Structures
Defines helper `mm(addr,size,prot)` and five test functions in a `struct test { void (*test)(void); int faults; }` table. Uses `VALGRIND_CHECK_MEM_IS_DEFINED` and `VALGRIND_MAKE_MEM_UNDEFINED` from `../memcheck.h`.

## Control Flow
The parent process runs each case in a child via `fork()`, then checks whether the child exits normally or dies with `SIGSEGV`/`SIGBUS` according to `faults`. Cases cover newly mapped memory, unmapped holes, remapping over undefined pages, `mprotect` effects on addressability, and definedness preservation across protection changes.

## Dependencies
Depends on `tests/sys_mman.h`, POSIX process control, resource limits, and page-size behavior. FreeBSD includes `<signal.h>` explicitly.

## Integration Points
The top-level Makefile distributes `addressable.vgtest`, stdout, and stderr expectations. The test validates Memcheck’s shadow state for virtual-memory lifecycle operations.

## Risks
Uses `MAP_FIXED` when remapping and intentionally faults in some cases. OS-specific signal choice can vary between `SIGSEGV` and `SIGBUS`, which the test accepts.

## Test/Build Signals
Build signal is generic C test compilation. Runtime signal is printed `Test N: PASS` lines and expected Memcheck errors only for the deliberately undefined ranges.
