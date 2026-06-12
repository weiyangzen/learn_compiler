# Research: sources/valgrind/memcheck/tests/clireq_nofill.c

## Purpose

`sources/valgrind/memcheck/tests/clireq_nofill.c` checks that mempool client requests do not incorrectly apply malloc/free fill patterns. The source is 42 lines and is intentionally small or targeted so the expected Memcheck behavior is easy to isolate.

## Important APIs and Data Structures

includes #include <string.h>, #include <stdio.h>, #include <stdlib.h>, #include <assert.h>, #include "valgrind.h", #include "../memcheck.h"; data types super; functions main; notable calls/client APIs malloc, free, VALGRIND_. Source comments identify the intent as: run with `valgrind -q --malloc-fill=0xaf --free-fill=0xdb`.

## Control Flow

Control flow starts at `main`, allocates memory and then inspects, frees, corrupts, or intentionally misuses it, then uses Valgrind/Memcheck client requests to manipulate shadow state or query diagnostics, and exits after the expected diagnostic or platform behavior has been produced.

## Dependencies

It depends on headers: #include <string.h>, #include <stdio.h>, #include <stdlib.h>, #include <assert.h>, #include "valgrind.h", #include "../memcheck.h".

## Integration Points

It integrates with Memcheck replacement allocators, syscall wrappers, client-request handling, stack unwinding, demangling, shadow-memory propagation, or platform filters according to the APIs it calls. The surrounding Valgrind test harness supplies compiler flags, runtime options, and expected-output comparison.

## Risks

Risks: allocator behavior and replacement-wrapper metadata must match the expected allocation family and block sizes; client-request arguments must describe the same bytes the later diagnostic relies on.

## Test and Build Signals

Build/test signals are successful compilation under the Valgrind testsuite, execution under Memcheck with the intended `.vgtest` options when present, and stderr/stdout matching the corresponding expected output after any listed filters. Meaningful failures are missing diagnostics, extra false positives, crashes inside Valgrind, or platform-gated compile failures.
