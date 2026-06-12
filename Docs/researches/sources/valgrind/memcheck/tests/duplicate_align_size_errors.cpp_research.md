# Research: sources/valgrind/memcheck/tests/duplicate_align_size_errors.cpp

## Purpose

`sources/valgrind/memcheck/tests/duplicate_align_size_errors.cpp` checks de-duplication of aligned allocation size/alignment diagnostics. The source is 51 lines and is intentionally small or targeted so the expected Memcheck behavior is easy to isolate.

## Important APIs and Data Structures

includes #include <new>, #include <cassert>, #include <cstdlib>, #include "tests/malloc.h", #include "../../config.h"; functions main; notable calls/client APIs malloc, free, aligned_alloc, new, delete. Source comments identify the intent as: Err_BadAlign alignment only / Err_BadAlign size and alignment.

## Control Flow

Control flow starts at `main`, allocates memory and then inspects, frees, corrupts, or intentionally misuses it, and exits after the expected diagnostic or platform behavior has been produced.

## Dependencies

It depends on headers: #include <new>, #include <cassert>, #include <cstdlib>, #include "tests/malloc.h", #include "../../config.h".

## Integration Points

It integrates with Memcheck replacement allocators, syscall wrappers, client-request handling, stack unwinding, demangling, shadow-memory propagation, or platform filters according to the APIs it calls. The surrounding Valgrind test harness supplies compiler flags, runtime options, and expected-output comparison.

## Risks

Risks: allocator behavior and replacement-wrapper metadata must match the expected allocation family and block sizes.

## Test and Build Signals

Build/test signals are successful compilation under the Valgrind testsuite, execution under Memcheck with the intended `.vgtest` options when present, and stderr/stdout matching the corresponding expected output after any listed filters. Meaningful failures are missing diagnostics, extra false positives, crashes inside Valgrind, or platform-gated compile failures.
