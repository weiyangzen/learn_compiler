# Research: sources/valgrind/none/tests/s390x/mvc.c

## Purpose
`mvc.c` tests move-character (`MVC`) and move-inverse (`MVCIN`) behavior, especially destructive and non-destructive overlap.

## Important APIs/Data Structures
The test uses global buffers `buffer`, `target`, `overlap`, and `full`. There are no reusable APIs beyond `main`.

## Control Flow
`main` performs a normal copy, several destructive overlap copies including maximum MVC length 256, a non-destructive overlap copy, and an inverse copy from the end of `buffer`. Assertions validate the max-length destructive fill case.

## Dependencies
It uses `stdio.h`, `assert.h`, `string.h`, and s390x inline assembly for `mvc`, `mvi`, and `mvcin`.

## Integration Points
This standalone test verifies Valgrind memory-copy semantics for string/move instructions with overlapping ranges.

## Risks
Overlap behavior is intentionally not equivalent to `memmove` in all cases; replacing with C library logic would lose the architectural semantics being tested.

## Test/Build Signals
Successful execution prints before/after buffers and reaches the end without assertion failure.
