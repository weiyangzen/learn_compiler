# Research: sources/uclibc-ng/libc/stdlib/random_r.c

## Purpose

`sources/uclibc-ng/libc/stdlib/random_r.c` implements the reentrant BSD/GNU random-number generator APIs using caller-supplied `struct random_data` state.

## Important APIs and Data Structures

Important APIs are `random_r`, `srandom_r`, `initstate_r`, `and setstate_r. Data structures include struct random_data`, `state arrays`, `front/rear pointers`, `generator type constants TYPE_0 through TYPE_4`, `degree/separation tables`, `and struct random_poly_info`.

## Control Flow

The generator chooses a polynomial based on state-buffer size, seeds state with a linear congruential sequence, warms the state by repeated `random_r` calls, and each `random_r` call advances front and rear pointers or uses the simple linear generator for `TYPE_0`.

## Dependencies

Direct dependencies: `<features.h>`, `<errno.h>`, `<limits.h>`, `<stddef.h>`, `<stdlib.h>`, `<unistd.h>`

## Integration Points

It integrates with stdlib random APIs, `rand`/`srand` compatibility aliases where present, and ABI-visible `struct random_data` behavior for reentrant calls.

## Risks

Risks include deterministic sequence compatibility, state buffer encoding for `setstate`, null/invalid argument error handling, pointer wraparound, and thread-safety differences between global and `_r` variants.

## Test and Build Signals

Signals are deterministic sequence tests for each state size, invalid argument tests expecting `EINVAL` where implemented, and build checks for exported symbols. Detected functions: random_r, srandom_r, initstate_r, setstate_r.
