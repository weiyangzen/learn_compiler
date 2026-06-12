# Research: sources/valgrind/memcheck/tests/darwin/pth-undocumented.c

## Purpose

`sources/valgrind/memcheck/tests/darwin/pth-undocumented.c` covers undocumented Darwin pthread directory-changing entry points. The source is 41 lines and is intentionally small or targeted so the expected Memcheck behavior is easy to isolate.

## Important APIs and Data Structures

includes #include <stdio.h>, #include <stdlib.h>, #include <sys/syscall.h>, #include <unistd.h>, #include <fcntl.h>; macros SYS___pthread_chdir, SYS___pthread_fchdir; functions __pthread_chdir, __pthread_fchdir, main; notable calls/client APIs pthread, read, open, fcntl, syscall.

## Control Flow

Control flow starts at `main`, uses thread or semaphore coordination before triggering the diagnostic, then invokes OS or libc syscalls whose parameters Memcheck should validate, and exits after the expected diagnostic or platform behavior has been produced.

## Dependencies

It depends on headers: #include <stdio.h>, #include <stdlib.h>, #include <sys/syscall.h>, #include <unistd.h>, #include <fcntl.h>; Darwin-specific libc/syscall behavior.

## Integration Points

It integrates with Memcheck replacement allocators, syscall wrappers, client-request handling, stack unwinding, demangling, shadow-memory propagation, or platform filters according to the APIs it calls. The surrounding Valgrind test harness supplies compiler flags, runtime options, and expected-output comparison.

## Risks

Risks: syscall errno, structure layout, and platform availability can vary; process/thread scheduling can affect ordering and output stability.

## Test and Build Signals

Build/test signals are successful compilation under the Valgrind testsuite, execution under Memcheck with the intended `.vgtest` options when present, and stderr/stdout matching the corresponding expected output after any listed filters. Meaningful failures are missing diagnostics, extra false positives, crashes inside Valgrind, or platform-gated compile failures.
