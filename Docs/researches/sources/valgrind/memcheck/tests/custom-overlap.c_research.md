# Research: sources/valgrind/memcheck/tests/custom-overlap.c

## Purpose

`sources/valgrind/memcheck/tests/custom-overlap.c` checks overlap diagnostics for custom or client-described memory operations. The source is 28 lines and is intentionally small or targeted so the expected Memcheck behavior is easy to isolate.

## Important APIs and Data Structures

includes #include <stdlib.h>, #include "valgrind.h"; functions main; notable calls/client APIs malloc, VALGRIND_. Source comments identify the intent as: Test for bug 100628: need to allow custom MALLOCLIKE blocks to overlap / with normal malloc() blocks in leak-checking -- if it happens, we ignore.

## Control Flow

Control flow starts at `main`, allocates memory and then inspects, frees, corrupts, or intentionally misuses it, then uses Valgrind/Memcheck client requests to manipulate shadow state or query diagnostics, and exits after the expected diagnostic or platform behavior has been produced.

## Dependencies

It depends on headers: #include <stdlib.h>, #include "valgrind.h".

## Integration Points

It integrates with Memcheck replacement allocators, syscall wrappers, client-request handling, stack unwinding, demangling, shadow-memory propagation, or platform filters according to the APIs it calls. The surrounding Valgrind test harness supplies compiler flags, runtime options, and expected-output comparison.

## Risks

Risks: allocator behavior and replacement-wrapper metadata must match the expected allocation family and block sizes; client-request arguments must describe the same bytes the later diagnostic relies on.

## Test and Build Signals

Build/test signals are successful compilation under the Valgrind testsuite, execution under Memcheck with the intended `.vgtest` options when present, and stderr/stdout matching the corresponding expected output after any listed filters. Meaningful failures are missing diagnostics, extra false positives, crashes inside Valgrind, or platform-gated compile failures.
