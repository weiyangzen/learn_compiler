# Research: sources/valgrind/memcheck/tests/accounting.c

## Purpose
Minimal regression test for a Valgrind `realloc()` accounting bug. It checks that an impossible realloc size fails without losing ownership of the original allocation.

## Important APIs/Data Structures
Uses `malloc`, `realloc`, `free`, and `assert`. The two tracked pointers are `p` for the original allocation and `r` for the failed realloc return.

## Control Flow
Allocate one byte, assert success, call `realloc(p, -1)`, assert the return is `NULL`, then free the original pointer and exit.

## Dependencies
Depends on libc allocation semantics and compiler handling of `-1` converted to `size_t`. The Makefile applies `@FLAG_W_ALLOC_SIZE_LARGER_THAN@` because the oversized allocation is deliberate.

## Integration Points
Registered as `accounting` in the top-level Memcheck tests and paired with `accounting.vgtest`/`accounting.stderr.exp`.

## Risks
The test intentionally relies on a huge allocation request failing; unusual allocators or compiler diagnostics can affect it. If realloc semantics are mis-modeled, Memcheck may report a leak or invalid free.

## Test/Build Signals
Builds as a generic `check_PROGRAMS` target. Passing signal is clean assertion completion and expected Memcheck stderr.
