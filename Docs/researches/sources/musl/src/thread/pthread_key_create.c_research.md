# Research: sources/musl/src/thread/pthread_key_create.c

## Purpose
This source file allocates thread-specific-storage keys and optional destructors.

## Important APIs/data structures
Functions defined here: `nodtor`, `dummy_0`, `__pthread_key_atfork`, `__pthread_key_create`, `__pthread_key_delete`, `__pthread_tsd_run_dtors`; weak/compat aliases: `dummy_0 -> __tl_lock`, `dummy_0 -> __tl_unlock`, `__pthread_key_create -> pthread_key_create`, `__pthread_key_delete -> pthread_key_delete`; notable state fields touched include `h`, `tsd`, `next`, `tsd_used`.

## Control flow
lock-free sections rely on atomic operations and retry loops around shared integer state; rwlock operations update reader/writer state with blocking fallbacks for contended cases; loops handle retry, list traversal, parser scanning, or cleanup until the required state transition completes.

## Dependencies
headers: `pthread_impl.h`, `fork_impl.h`; internal/public callees referenced: `__pthread_key_atfork`, `__pthread_rwlock_rdlock`, `__pthread_rwlock_unlock`, `__pthread_key_create`, `__pthread_self`, `__pthread_rwlock_wrlock`, `__pthread_key_delete`, `__block_app_sigs`, `__tl_lock`, `__tl_unlock`, `__restore_sigs`, `__pthread_tsd_run_dtors`; current thread descriptor from musl TLS.

## Integration points
integrates with musl pthread/C11 thread headers and the internal pthread descriptor layout; weak aliases preserve ABI names and compatibility entry points.

## Risks
concurrency ordering and lifetime rules are subtle because state may be shared with exiting or asynchronously cancelled threads; allocation and mapping failures must leave caller-visible state consistent.

## Test/build signals
build signal: this file should compile under musl’s normal per-architecture object rules with the included headers available; thread tests should exercise uncontended, contended, timed, cancellation, and process-shared variants where applicable.
