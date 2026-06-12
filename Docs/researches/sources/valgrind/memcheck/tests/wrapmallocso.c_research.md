# Research: sources/valgrind/memcheck/tests/wrapmallocso.c

## Purpose

`wrapmallocso.c` defines fake `malloc()` and `free()` functions for a shared-library interposition test. Under Memcheck, these functions should be intercepted such that their diagnostic prints do not appear.

## Important APIs/Data Structures

It defines `void *malloc(size_t size)` and `void free(void *ptr)`. Both print a message; `malloc()` returns `NULL`, and `free()` does nothing.

## Control Flow

If these functions execute, `malloc()` prints `malloc` and returns `NULL`, while `free()` prints `free`. The intended Memcheck path intercepts allocation before these functions' bodies affect the test.

## Dependencies

It depends on standard I/O and allocation type definitions from `<stdlib.h>`. Correct behavior depends on shared-library build and dynamic interposition.

## Integration Points

It is the companion interposer for `wrapmalloc.c`. The test validates Memcheck's malloc/free replacement precedence over user interposed allocation functions in a shared library.

## Risks

If Memcheck fails to intercept, returning `NULL` could change application behavior. Link order and symbol visibility are critical to the test.

## Test/Build Signals

Successful Memcheck execution of the paired test should not show this file's `malloc` or `free` prints. Native/interposed execution may show them.
