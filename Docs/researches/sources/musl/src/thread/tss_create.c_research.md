# Research: sources/musl/src/thread/tss_create.c

## Purpose
This source file implements C11 thread-specific-storage wrappers around pthread key APIs. In this file the primary exported implementation is `tss_create`.

## Important APIs/data structures
Functions defined here: `tss_create`; notable state fields touched include `h`.

## Control flow
the file is mostly a straight-through wrapper: validate inputs, delegate to the internal helper or syscall, and return the musl/POSIX result.

## Dependencies
headers: `threads.h`, `pthread.h`; internal/public callees referenced: `__pthread_key_create`.

## Integration points
integrates with musl pthread/C11 thread headers and the internal pthread descriptor layout.

## Risks
concurrency ordering and lifetime rules are subtle because state may be shared with exiting or asynchronously cancelled threads.

## Test/build signals
build signal: this file should compile under musl’s normal per-architecture object rules with the included headers available; thread tests should exercise uncontended, contended, timed, cancellation, and process-shared variants where applicable.
