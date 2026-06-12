# Research: sources/musl/src/thread/lock_ptc.c

## Purpose
This source file serializes pthread create and fork-sensitive transitions through musl internal locks.

## Important APIs/data structures
Functions defined here: `__inhibit_ptc`, `__acquire_ptc`, `__release_ptc`; notable state fields touched include `h`.

## Control flow
rwlock operations update reader/writer state with blocking fallbacks for contended cases.

## Dependencies
headers: `pthread.h`; internal/public callees referenced: `__inhibit_ptc`, `pthread_rwlock_wrlock`, `__acquire_ptc`, `pthread_rwlock_rdlock`, `__release_ptc`, `pthread_rwlock_unlock`.

## Integration points
integrates with musl pthread/C11 thread headers and the internal pthread descriptor layout.

## Risks
concurrency ordering and lifetime rules are subtle because state may be shared with exiting or asynchronously cancelled threads.

## Test/build signals
build signal: this file should compile under musl’s normal per-architecture object rules with the included headers available; thread tests should exercise uncontended, contended, timed, cancellation, and process-shared variants where applicable.
