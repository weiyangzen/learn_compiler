# Research: sources/valgrind/memcheck/tests/badfree.c

## Purpose

`sources/valgrind/memcheck/tests/badfree.c` checks invalid-free diagnostics for a wild pointer and for a stack object passed through a helper. The source is 29 lines and is intentionally small or targeted so the expected Memcheck behavior is easy to isolate.

## Important APIs and Data Structures

includes #include <stdio.h>, #include <stdlib.h>; functions main, return_arg; notable calls/client APIs free. Source comments identify the intent as: Free a pointer to Never-Never Land / Free a pointer to a stack block.

## Control Flow

Control flow starts at `main`, runs a direct sequence from `main` through the helper functions named above to trigger the intended condition, and exits after the expected diagnostic or platform behavior has been produced.

## Dependencies

It depends on headers: #include <stdio.h>, #include <stdlib.h>.

## Integration Points

It integrates with Memcheck replacement allocators, syscall wrappers, client-request handling, stack unwinding, demangling, shadow-memory propagation, or platform filters according to the APIs it calls. The surrounding Valgrind test harness supplies compiler flags, runtime options, and expected-output comparison.

## Risks

Risks: allocator behavior and replacement-wrapper metadata must match the expected allocation family and block sizes.

## Test and Build Signals

Build/test signals are successful compilation under the Valgrind testsuite, execution under Memcheck with the intended `.vgtest` options when present, and stderr/stdout matching the corresponding expected output after any listed filters. Meaningful failures are missing diagnostics, extra false positives, crashes inside Valgrind, or platform-gated compile failures.
