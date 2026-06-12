# Research: sources/newlib-cygwin/newlib/libc/search/hash_log2.c

## Purpose
Provides an integer log2 helper used by Berkeley hash bucket/page calculations.

## Important APIs/Data Structures
`__log2(__uint32_t)`.

## Control Flow
The helper shifts the input until it finds the highest relevant power-of-two position and returns the integer exponent used by bucket-to-page math.

## Dependencies
`sys/types.h` and `db_local.h`.

## Integration Points
Called by hash page addressing macros and split/overflow calculations.

## Risks
Incorrect results map buckets to wrong pages and corrupt database access. Edge inputs must match callers' assumptions about nonzero values.

## Test/Build Signals
Tests should validate powers of two, adjacent non-powers, and bucket numbers used at split boundaries.
