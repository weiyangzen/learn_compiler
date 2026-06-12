# Research: sources/musl/src/thread/pthread_join.c

## Purpose
This source file implements joining with a target thread and reclaiming detached thread resources.

## Important APIs/data structures
Functions defined here: `dummy1`, `__pthread_timedjoin_np`, `__pthread_join`, `__pthread_tryjoin_np`; weak/compat aliases: `dummy1 -> __tl_sync`, `__pthread_tryjoin_np -> pthread_tryjoin_np`, `__pthread_timedjoin_np -> pthread_timedjoin_np`, `__pthread_join -> pthread_join`; local macros/constants: `_GNU_SOURCE`; struct types referenced: `timespec`; notable state fields touched include `h`, `detach_state`, `result`, `map_base`, `map_size`.

## Control flow
wait/wake paths use musl futex helpers so callers block only after publishing state visible to other threads; loops handle retry, list traversal, parser scanning, or cleanup until the required state transition completes.

## Dependencies
headers: `pthread_impl.h`, `sys/mman.h`; internal/public callees referenced: `__pthread_timedjoin_np`, `__pthread_testcancel`, `__pthread_setcancelstate`, `__timedwait_cp`, `__tl_sync`, `__munmap`, `__pthread_join`, `__pthread_tryjoin_np`.

## Integration points
integrates with musl pthread/C11 thread headers and the internal pthread descriptor layout; weak aliases preserve ABI names and compatibility entry points.

## Risks
concurrency ordering and lifetime rules are subtle because state may be shared with exiting or asynchronously cancelled threads; allocation and mapping failures must leave caller-visible state consistent.

## Test/build signals
build signal: this file should compile under musl’s normal per-architecture object rules with the included headers available; thread tests should exercise uncontended, contended, timed, cancellation, and process-shared variants where applicable.
