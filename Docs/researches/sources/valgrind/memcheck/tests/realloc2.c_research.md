# Research: sources/valgrind/memcheck/tests/realloc2.c

## Purpose

`realloc2.c` is a regression test for historical Memcheck malloc-list handling when multiple blocks hash to the same list and are reallocated.

## Important APIs and Data Structures

The test uses a loop-local `char *p`, `malloc`, two `realloc` calls, and `free`. Allocation sizes cycle from 10 through 1000 bytes before resizing to 500 and then 600 bytes.

## Control Flow

`main` runs 10000 iterations. Each iteration allocates a block based on `i % 100`, reallocates it to 500 bytes, reallocates it again to 600 bytes, then frees it.

## Dependencies

It depends on `stdlib` and `stdio`, with meaningful validation supplied by Memcheck heap bookkeeping.

## Integration Points

The file integrates with Memcheck's malloc-list/hash-table management for allocation, realloc update ordering, and free removal.

## Risks

The test assumes allocations succeed and does not write into the blocks, so it specifically targets metadata integrity rather than data preservation.

## Test and Build Signals

Expected execution is silent and error-free. Regressions would appear as Memcheck internal heap metadata errors, invalid frees, or crashes during repeated realloc.
