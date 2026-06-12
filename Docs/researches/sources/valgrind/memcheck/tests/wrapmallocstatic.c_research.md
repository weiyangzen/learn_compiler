# Research: sources/valgrind/memcheck/tests/wrapmallocstatic.c

## Purpose

`wrapmallocstatic.c` tests malloc/free interposition when fake allocation functions are defined directly in the executable. It checks that Memcheck still intercepts allocation calls instead of letting the fake functions run.

## Important APIs/Data Structures

The file defines `main()`, a fake `malloc(size_t)`, and a fake `free(void *)`. The fake functions print messages and do not allocate real memory.

## Control Flow

`main()` prints `start`, calls `malloc(1024)`, calls `free(p)`, prints `done`, and exits. If Memcheck replacement works, the fake malloc/free messages are suppressed and allocation behaves safely.

## Dependencies

It depends on standard I/O and `<stdlib.h>`. The test semantics depend on Memcheck's allocator replacement and symbol-interposition rules for executable-defined functions.

## Integration Points

This complements `wrapmallocso.c` by testing executable-local interposition rather than shared-library interposition.

## Risks

Without Memcheck interception, `malloc()` returns `NULL`, so this is not a general allocation implementation. Expected output differs sharply between native and Memcheck runs.

## Test/Build Signals

Success under Memcheck is `start` and `done` without fake `malloc`/`free` messages and without allocation diagnostics.
