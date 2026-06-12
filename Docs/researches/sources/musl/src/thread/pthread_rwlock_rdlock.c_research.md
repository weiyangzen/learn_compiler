# Research: sources/musl/src/thread/pthread_rwlock_rdlock.c

## Purpose
This source file implements pthread read/write lock API surface or rwlock attribute handling. In this file the primary exported implementation is `__pthread_rwlock_rdlock`.

## Important APIs/data structures
Functions defined here: `__pthread_rwlock_rdlock`; weak/compat aliases: `__pthread_rwlock_rdlock -> pthread_rwlock_rdlock`; notable state fields touched include `h`.

## Control flow
rwlock operations update reader/writer state with blocking fallbacks for contended cases.

## Dependencies
headers: `pthread_impl.h`; internal/public callees referenced: `__pthread_rwlock_rdlock`, `__pthread_rwlock_timedrdlock`.

## Integration points
integrates with musl pthread/C11 thread headers and the internal pthread descriptor layout; weak aliases preserve ABI names and compatibility entry points.

## Risks
concurrency ordering and lifetime rules are subtle because state may be shared with exiting or asynchronously cancelled threads.

## Test/build signals
build signal: this file should compile under musl’s normal per-architecture object rules with the included headers available; thread tests should exercise uncontended, contended, timed, cancellation, and process-shared variants where applicable.
