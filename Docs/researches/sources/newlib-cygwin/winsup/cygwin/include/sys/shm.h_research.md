# Research: sources/newlib-cygwin/winsup/cygwin/include/sys/shm.h

## Purpose

`sources/newlib-cygwin/winsup/cygwin/include/sys/shm.h` is a compatibility wrapper that exposes System V shared-memory declarations through the standard `shm.h` path.

## Important APIs/Data Structures

`shmget`, `shmat`, `shmdt`, `shmctl`, shared-memory structures, and constants from `cygwin/shm.h`

## Control Flow

There is no runtime control flow in this header. Inclusion is guarded, then the file delegates to the Cygwin-specific provider header so portable code can include the conventional POSIX/Linux path.

## Dependencies

Direct dependencies are `cygwin/shm.h`.

## Integration Points

It integrates source code that expects `shm.h` with the Cygwin implementation header and the libc build/install include layout.

## Risks

The main risk is ABI or macro drift between the wrapper path and the provider header. Because this file intentionally adds little logic, accidental extra declarations here could create duplicate or inconsistent public interfaces.

## Test/Build Signals

Build signals are successful preprocessing and compilation of consumers including `shm.h` and the delegated provider header.
