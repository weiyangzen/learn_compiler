# Research: sources/uclibc-ng/libpthread/nptl/pthread_condattr_setpshared.c

## Purpose
Sets condvar process-sharing mode in condition attributes.

## Important APIs/Data Structures
`pthread_condattr_setpshared`; updates bit 0 of `value`.

## Control Flow
Validates private/shared constants and stores whether the value is not `PTHREAD_PROCESS_PRIVATE`.

## Dependencies
Depends on `pthreadP.h`, packed `struct pthread_condattr.value` layout, POSIX clock and pshared constants, and kernel timer support where clock probing is needed.

## Integration Points
Consumed by `pthread_cond_init` and condition wait implementations to choose futex sharing and timeout clock behavior.

## Risks
The bit packing must stay synchronized with condvar initialization and wait code. Clock probing/time64 paths must report `EINVAL` consistently for unsupported clocks.

## Test/Build Signals
Tests should round-trip pshared and clock values, reject invalid clocks/modes, and run timed waits using each accepted clock.
