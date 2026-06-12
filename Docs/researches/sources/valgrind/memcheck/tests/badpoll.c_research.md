# Research: sources/valgrind/memcheck/tests/badpoll.c

## Purpose

`sources/valgrind/memcheck/tests/badpoll.c` checks `poll` wrapper validation for both short addressable buffers and undefined descriptor fields. The source is 25 lines and is intentionally small or targeted so the expected Memcheck behavior is easy to isolate.

## Important APIs and Data Structures

includes #include <assert.h>, #include <stdlib.h>, #include <poll.h>; data types pollfd; functions main; notable calls/client APIs malloc, poll. Source comments identify the intent as: At one point, poll()'s checking was not done accurately. This test / exposes this -- previously Memcheck only found one error, now if finds.

## Control Flow

Control flow starts at `main`, allocates memory and then inspects, frees, corrupts, or intentionally misuses it, then invokes OS or libc syscalls whose parameters Memcheck should validate, and exits after the expected diagnostic or platform behavior has been produced.

## Dependencies

It depends on headers: #include <assert.h>, #include <stdlib.h>, #include <poll.h>.

## Integration Points

It integrates with Memcheck replacement allocators, syscall wrappers, client-request handling, stack unwinding, demangling, shadow-memory propagation, or platform filters according to the APIs it calls. The surrounding Valgrind test harness supplies compiler flags, runtime options, and expected-output comparison.

## Risks

Risks: allocator behavior and replacement-wrapper metadata must match the expected allocation family and block sizes; syscall errno, structure layout, and platform availability can vary.

## Test and Build Signals

Build/test signals are successful compilation under the Valgrind testsuite, execution under Memcheck with the intended `.vgtest` options when present, and stderr/stdout matching the corresponding expected output after any listed filters. Meaningful failures are missing diagnostics, extra false positives, crashes inside Valgrind, or platform-gated compile failures.
