# Research: sources/valgrind/memcheck/tests/darwin/mkfifo.c

## Purpose

`sources/valgrind/memcheck/tests/darwin/mkfifo.c` tests Darwin FIFO creation syscall/path handling. The source is 31 lines and is intentionally small or targeted so the expected Memcheck behavior is easy to isolate.

## Important APIs and Data Structures

includes #include <stdio.h>, #include <stdlib.h>, #include <sys/syscall.h>, #include <unistd.h>, #include <fcntl.h>; macros SYS_mkfifo; functions mkfifo, main; notable calls/client APIs fcntl, mkfifo, syscall.

## Control Flow

Control flow starts at `main`, invokes OS or libc syscalls whose parameters Memcheck should validate, and exits after the expected diagnostic or platform behavior has been produced.

## Dependencies

It depends on headers: #include <stdio.h>, #include <stdlib.h>, #include <sys/syscall.h>, #include <unistd.h>, #include <fcntl.h>; Darwin-specific libc/syscall behavior.

## Integration Points

It integrates with Memcheck replacement allocators, syscall wrappers, client-request handling, stack unwinding, demangling, shadow-memory propagation, or platform filters according to the APIs it calls. The surrounding Valgrind test harness supplies compiler flags, runtime options, and expected-output comparison.

## Risks

Risks: syscall errno, structure layout, and platform availability can vary.

## Test and Build Signals

Build/test signals are successful compilation under the Valgrind testsuite, execution under Memcheck with the intended `.vgtest` options when present, and stderr/stdout matching the corresponding expected output after any listed filters. Meaningful failures are missing diagnostics, extra false positives, crashes inside Valgrind, or platform-gated compile failures.
