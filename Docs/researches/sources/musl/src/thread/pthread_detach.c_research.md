# Research: sources/musl/src/thread/pthread_detach.c

## Purpose
This source file marks a pthread detached and handles the already-exited race.

## Important APIs/data structures
Functions defined here: `__pthread_detach`; weak/compat aliases: `__pthread_detach -> pthread_detach`, `__pthread_detach -> thrd_detach`; notable state fields touched include `h`, `detach_state`.

## Control flow
lock-free sections rely on atomic operations and retry loops around shared integer state.

## Dependencies
headers: `pthread_impl.h`, `threads.h`; internal/public callees referenced: `__pthread_detach`, `__pthread_setcancelstate`, `__pthread_join`.

## Integration points
integrates with musl pthread/C11 thread headers and the internal pthread descriptor layout; weak aliases preserve ABI names and compatibility entry points.

## Risks
concurrency ordering and lifetime rules are subtle because state may be shared with exiting or asynchronously cancelled threads.

## Test/build signals
build signal: this file should compile under musl’s normal per-architecture object rules with the included headers available; thread tests should exercise uncontended, contended, timed, cancellation, and process-shared variants where applicable.
