# Research: sources/nasm/nasmlib/bsi.c

## Purpose
Provides binary search helpers for sorted string arrays, with case-sensitive and case-insensitive variants.

## Important APIs/Data Structures
Exports `bsi(const char *string, const char **array, int size)` and `bsii(...)`. Both return the matching index or `-1`.

## Control Flow
Both functions maintain exclusive low/high bounds (`i`, `j`), probe the midpoint, compare, and narrow until a match is found or the search interval is exhausted.

## Dependencies
Depends on `compiler.h` and `nasmlib.h`; `bsii` uses `nasm_stricmp`.

## Integration Points
Reusable lookup utility for static sorted tables where perfect hashing would be unnecessary.

## Risks
Requires the input array to be sorted according to the same comparison function. Duplicate entries return an arbitrary matching midpoint, not necessarily first occurrence.

## Test/Build Signals
Tests should cover missing values, boundary entries, odd/even array sizes, and case-insensitive lookup with mixed-case input.
