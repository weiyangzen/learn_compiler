# Research: sources/musl/src/thread/pthread_once.c

## Purpose
This source file implements a small libc source unit in the listed subset.

## Important APIs/data structures
Functions defined here: `undo`, `__pthread_once_full`, `__pthread_once`; weak/compat aliases: `__pthread_once -> pthread_once`; notable state fields touched include `h`.

## Control flow
wait/wake paths use musl futex helpers so callers block only after publishing state visible to other threads; lock-free sections rely on atomic operations and retry loops around shared integer state; loops handle retry, list traversal, parser scanning, or cleanup until the required state transition completes.

## Dependencies
headers: `pthread_impl.h`; internal/public callees referenced: `__wake`, `__pthread_once_full`, `pthread_cleanup_push`, `pthread_cleanup_pop`, `__wait`, `__pthread_once`.

## Integration points
integrates with musl pthread/C11 thread headers and the internal pthread descriptor layout; weak aliases preserve ABI names and compatibility entry points.

## Risks
concurrency ordering and lifetime rules are subtle because state may be shared with exiting or asynchronously cancelled threads.

## Test/build signals
build signal: this file should compile under musl’s normal per-architecture object rules with the included headers available; thread tests should exercise uncontended, contended, timed, cancellation, and process-shared variants where applicable.
