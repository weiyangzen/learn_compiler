# Research: sources/uclibc-ng/libc/stdlib/malloc-standard/reallocarray.c

## Purpose

`sources/uclibc-ng/libc/stdlib/malloc-standard/reallocarray.c` implements `reallocarray`, a checked multiplication wrapper around `realloc` for array allocations.

## Important APIs and Data Structures

Important APIs are `reallocarray`, `realloc`, `errno`, `and ENOMEM. The key data relationship is m * n` with an overflow guard before byte-size allocation.

## Control Flow

The function checks `n && m > -1 / n`; on overflow it sets `errno` to `ENOMEM` and returns null. Otherwise it calls `realloc(ptr, m * n)`.

## Dependencies

Direct dependencies: `<errno.h>`, `<stdlib.h> It depends on the selected allocator's realloc` semantics.

## Integration Points

It integrates with BSD/GNU-compatible allocation APIs and gives callers a safer replacement for manual `realloc(ptr, m * n)`.

## Risks

Risks are limited but important: any change to the overflow expression or size type assumptions can reintroduce wraparound allocation bugs.

## Test and Build Signals

Signals are compilation plus tests for zero factors, ordinary growth, maximum-size overflow, and `errno` preservation expectations.
