# Research: sources/uclibc-ng/libc/stdlib/rand_r.c

## Purpose

`sources/uclibc-ng/libc/stdlib/rand_r.c` implements the ISO/POSIX `rand` family entry point `rand_r`.

## Important APIs and Data Structures

Important APIs are `rand` or `rand_r`, integer seed state, and the linear-congruential update used to produce `RAND_MAX`-bounded values.

## Control Flow

Each call advances seed state and returns the high-order pseudo-random bits. The reentrant variant uses caller-provided seed storage while `rand` uses libc-global state.

## Dependencies

Direct dependencies: `<stdlib.h>`

## Integration Points

It integrates with `srand`/`random` compatibility expectations in stdlib.

## Risks

Risks include sequence compatibility, thread-safety for global state, and modulo/range differences across configurations.

## Test and Build Signals

Signals are deterministic sequence tests for known seeds and `_r` state isolation tests.
