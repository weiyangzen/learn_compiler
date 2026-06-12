# Research: sources/valgrind/memcheck/tests/realloc1.c

## Purpose

`realloc1.c` is a simple realloc growth smoke test for Memcheck's heap tracking. The source comment notes the original intent is unclear, but it still exercises repeated realloc and writes to newly added bytes.

## Important APIs and Data Structures

The program uses `char *p`, loop index `i`, `malloc(1)`, `realloc(p, i)`, and writes `p[i-1] = 'z'` after each growth.

## Control Flow

`main` allocates one byte, then grows the allocation from size 2 through 49. After each successful realloc, it writes the last byte of the current allocation and exits without freeing.

## Dependencies

It depends on `stdio` and `stdlib`. Memcheck supplies heap metadata validation externally.

## Integration Points

This test integrates with Memcheck's malloc/realloc replacement path, especially addressability of bytes added by realloc growth.

## Risks

The test does not check `realloc` for null and intentionally leaks at exit, so harness expectations must account for that. Its coverage is broad but shallow.

## Test and Build Signals

Expected behavior is silent successful completion with no invalid write diagnostics for `p[i-1]`. Any realloc failure would likely lead to a crash rather than a clean assertion.
