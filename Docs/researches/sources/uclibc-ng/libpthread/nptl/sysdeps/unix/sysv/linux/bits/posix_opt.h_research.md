# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/bits/posix_opt.h

## Purpose
- POSIX options feature header for Linux NPTL; it advertises which optional POSIX capabilities are available at compile time.

## Important APIs/Data Structures
- Defines `_POSIX_*` and `_XOPEN_*` option macros for threads, realtime, timers, barriers, spin locks, robust mutexes, mapped files, semaphores, and related interfaces.

## Control Flow
- Header-only feature selection; preprocessor conditionals in libc and applications branch on these macros.

## Dependencies
- Depends on configured uClibc feature set and Linux kernel support for realtime, mqueue, mmap, futex, and threading primitives.

## Integration Points
- Included through POSIX public headers to expose or hide APIs and report conformance values.

## Risks
- Over-advertising an option causes link/runtime failures; under-advertising hides available APIs and can break configure scripts.

## Test/Build Signals
- Signals include public header conformance checks, feature-test macro builds, and runtime smoke tests for advertised POSIX options.
