# Research: sources/uclibc-ng/libc/stdlib/seed48_r.c

## Purpose

`sources/uclibc-ng/libc/stdlib/seed48_r.c` implements `seed48_r`, one member of the POSIX/SVID `drand48` pseudo-random family.

## Important APIs and Data Structures

The important API is `seed48_r`. It operates on `struct drand48_data`, three 16-bit seed words, and shared 48-bit linear-congruential state conventions exposed through `<stdlib.h>`.

## Control Flow

The function prepares or consumes seed state, then delegates to the reentrant helper family where applicable. Return-oriented variants transform the generated 48-bit state into signed or nonnegative long results; seed variants update the state and multiplier/addend defaults.

## Dependencies

Direct dependencies: `<stdlib.h>`, `<string.h>`, `<limits.h> The non-reentrant wrappers depend on global state managed by the corresponding _r` routines; reentrant files depend on caller-provided state storage.

## Integration Points

It integrates with `drand48`, `erand48`, `lrand48`, and other stdlib random APIs by sharing seed layout and update constants.

## Risks

Risks include ABI-visible state layout mistakes, thread-safety confusion between global and `_r` variants, and signed-range truncation differences for `mrand48` versus `nrand48`.

## Test and Build Signals

Signals are compilation plus deterministic sequence tests against known `drand48` vectors, including zero seed, reseeding, and `_r` state isolation.
