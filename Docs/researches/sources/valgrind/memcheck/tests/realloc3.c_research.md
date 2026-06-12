# Research: sources/valgrind/memcheck/tests/realloc3.c

## Purpose

`realloc3.c` verifies that Memcheck updates allocation execution contexts when `realloc` keeps the same size, shrinks a block, or grows a block. It targets misleading historical error locations that pointed to the original `malloc`.

## Important APIs and Data Structures

The file uses three `int *` blocks `x`, `y`, and `z`, sizes 5, 10, and 2 bytes as requested from `malloc`, and three `realloc` calls to size 5. It then reads `x[5]`, `y[5]`, and `z[5]` to force address errors.

## Control Flow

`main` allocates three blocks, reallocates one to the same size, one smaller, and one larger, then performs out-of-bounds comparisons against `0xdeadbeef` and returns the sum of boolean results.

## Dependencies

It depends on `stdlib`. The test intentionally relies on Memcheck diagnostics for invalid reads and allocation-context reporting.

## Integration Points

It integrates with Memcheck's heap metadata and error reporting, especially the stored allocation stack trace after realloc.

## Risks

The allocation sizes are byte counts despite `int *` typing; this is intentional for small-block boundary diagnostics. Changing them to `sizeof(int)` units would change the tested addresses and reports.

## Test and Build Signals

Expected Memcheck output should attribute invalid reads to blocks allocated by the relevant `realloc` call, not only to the original `malloc`.
