# Research: sources/valgrind/memcheck/tests/wrapmalloc.c

## Purpose

`wrapmalloc.c` tests a program whose malloc/free calls are intended to be intercepted by Memcheck despite malloc/free interposition in a related test setup.

## Important APIs/Data Structures

The only function is `main()`, which calls `malloc(1024)` and `free(p)` around `start` and `done` messages.

## Control Flow

`main()` prints `start`, allocates 1024 bytes, frees the pointer, prints `done`, and exits.

## Dependencies

It depends on standard I/O and libc allocation. In the full test setup it may be linked or run with `wrapmallocso.c`.

## Integration Points

This file pairs with the malloc interposition shared-library test to verify that Memcheck intercepts allocations even when user-provided malloc/free symbols exist.

## Risks

The source alone does not define fake malloc/free, so the test meaning depends on build/link configuration. If interposition is not active, it only tests ordinary allocation.

## Test/Build Signals

Successful Memcheck behavior prints `start` and `done` without fake malloc/free messages from the interposer and without leak reports.
