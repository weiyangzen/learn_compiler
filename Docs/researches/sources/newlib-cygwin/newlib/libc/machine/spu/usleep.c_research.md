# Research: sources/newlib-cygwin/newlib/libc/machine/spu/usleep.c

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/spu/usleep.c` implements `usleep` in terms of `nanosleep`, looping on interrupt and returning residual seconds on `EINTR`.

## Important APIs and Data Structures

- Direct includes: `errno.h`, `time.h`, `unistd.h`.

## Control Flow

`usleep` converts microseconds into `timespec` seconds/nanoseconds, retries `nanosleep` with the remaining interval, returns zero on completion, returns the residual seconds on `EINTR`, and returns -1 for other errors.

## Dependencies

The file depends on direct includes `errno.h`, `time.h`, `unistd.h`.

## Integration Points

This file contributes SPU machine-specific headers or utility code consumed by the rest of the SPU libc port.

## Risks

The main risk is ABI drift between this machine-specific file and the surrounding newlib target configuration.

## Test and Build Signals

Source size signal: 18 lines. the relevant target configuration should compile this file and run ABI smoke tests for its exported surface.
