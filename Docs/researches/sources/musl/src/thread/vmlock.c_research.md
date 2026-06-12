# Research: sources/musl/src/thread/vmlock.c

## Purpose
This source file tracks virtual-memory locking around operations that must be serialized with thread list changes.

## Important APIs/data structures
Functions defined here: `__vm_wait`, `__vm_lock`, `__vm_unlock`; notable state fields touched include `h`.

## Control flow
wait/wake paths use musl futex helpers so callers block only after publishing state visible to other threads; lock-free sections rely on atomic operations and retry loops around shared integer state; loops handle retry, list traversal, parser scanning, or cleanup until the required state transition completes.

## Dependencies
headers: `pthread_impl.h`, `fork_impl.h`; internal/public callees referenced: `__vm_wait`, `__wait`, `__vm_lock`, `__vm_unlock`, `__wake`.

## Integration points
integrates with musl pthread/C11 thread headers and the internal pthread descriptor layout.

## Risks
concurrency ordering and lifetime rules are subtle because state may be shared with exiting or asynchronously cancelled threads.

## Test/build signals
build signal: this file should compile under musl’s normal per-architecture object rules with the included headers available; thread tests should exercise uncontended, contended, timed, cancellation, and process-shared variants where applicable.
