# Research: sources/valgrind/memcheck/tests/x86-freebsd/reallocarray.c

## Purpose

`reallocarray.c` tests Memcheck leak accounting and overflow handling around FreeBSD's `reallocarray()` API.

## Important APIs/Data Structures

The test uses pointer `pi`, `reallocarray()`, `free()`, `assert()`, `errno`, `SIZE_MAX`, and Memcheck client requests `VALGRIND_DO_LEAK_CHECK`, `VALGRIND_DO_ADDED_LEAK_CHECK`, and `VALGRIND_DO_CHANGED_LEAK_CHECK`.

## Control Flow

`main()` starts with a leak check, allocates an int array, reallocates with zero element count and zero element size cases, frees, repeats allocation, and finally requests a huge multiplication that should fail with `NULL` and `ENOMEM`. Leak-check client requests bracket each stage.

## Dependencies

It depends on `<stdlib.h>`, `<errno.h>`, `<stdint.h>`, assertions, and `../../memcheck.h` for Valgrind client requests.

## Integration Points

The FreeBSD x86 Makefile compiles it with allocation-size warning suppression. It validates Memcheck's understanding of `reallocarray()` allocation, deallocation, and failed-overflow semantics.

## Risks

`reallocarray(pi, 0, size)` and `reallocarray(pi, n, 0)` semantics can vary across libc implementations. `errno == ENOMEM` is required for the overflow case. Leak-check output must be expected precisely.

## Test/Build Signals

Success includes assertions passing, expected leak-check deltas, and no unexpected live allocation after `free()`/failed overflow.
