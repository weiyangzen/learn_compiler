# Research: sources/valgrind/memcheck/tests/darwin/scalar.h

## Purpose

`sources/valgrind/memcheck/tests/darwin/scalar.h` provides shared macros and constants for Darwin scalar syscall-parameter tests. The source is 64 lines and is intentionally small or targeted so the expected Memcheck behavior is easy to isolate.

## Important APIs and Data Structures

includes #include <assert.h>, #include <errno.h>, #include <fcntl.h>, #include <stdio.h>, #include <stdlib.h>, #include "pub_tool_basics.h"; macros GO, GO_UNIMP, SY, FAIL, SUCC, SUCC_OR_FAIL; notable calls/client APIs fcntl, syscall. Source comments identify the intent as: Since we use vki_unistd.h, we can't include <unistd.h>. So we have to / declare this ourselves..

## Control Flow

Control flow starts at `main`, invokes OS or libc syscalls whose parameters Memcheck should validate, and exits after the expected diagnostic or platform behavior has been produced.

## Dependencies

It depends on headers: #include <assert.h>, #include <errno.h>, #include <fcntl.h>, #include <stdio.h>, #include <stdlib.h>, #include "pub_tool_basics.h", #include "vki/vki-scnums-darwin.h", #include "pub_tool_vkiscnums.h"; Darwin-specific libc/syscall behavior.

## Integration Points

It integrates with Memcheck replacement allocators, syscall wrappers, client-request handling, stack unwinding, demangling, shadow-memory propagation, or platform filters according to the APIs it calls. The surrounding Valgrind test harness supplies compiler flags, runtime options, and expected-output comparison.

## Risks

Risks: syscall errno, structure layout, and platform availability can vary.

## Test and Build Signals

Build/test signals are successful compilation under the Valgrind testsuite, execution under Memcheck with the intended `.vgtest` options when present, and stderr/stdout matching the corresponding expected output after any listed filters. Meaningful failures are missing diagnostics, extra false positives, crashes inside Valgrind, or platform-gated compile failures.
