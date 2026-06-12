# Research: sources/uclibc-ng/libc/stdlib/random.c

## Purpose

`sources/uclibc-ng/libc/stdlib/random.c` implements the non-reentrant BSD/GNU `random` family using internal global state protected by libc locking.

## Important APIs and Data Structures

Important APIs are `srandom`, `initstate`, `setstate`, `and random`, plus the same generator type, degree, separation, state-table, front-pointer, and rear-pointer concepts as the reentrant implementation.

## Control Flow

Public calls lock shared state, seed or switch the current state table, and generate values by adding front and rear state words, discarding the least-random bit, and advancing cyclic pointers.

## Dependencies

Direct dependencies: `<features.h>`, `<limits.h>`, `<stddef.h>`, `<stdlib.h>`, `<bits/uClibc_mutex.h>`

## Integration Points

It integrates with stdlib random APIs, `rand`/`srand` compatibility aliases where present, and ABI-visible `struct random_data` behavior for reentrant calls.

## Risks

Risks include deterministic sequence compatibility, state buffer encoding for `setstate`, null/invalid argument error handling, pointer wraparound, and thread-safety differences between global and `_r` variants.

## Test and Build Signals

Signals are deterministic sequence tests for each state size, invalid argument tests expecting `EINVAL` where implemented, and build checks for exported symbols. Detected functions: srandom, initstate, setstate, random.
