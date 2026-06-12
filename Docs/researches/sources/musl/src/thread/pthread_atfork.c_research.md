# Research: sources/musl/src/thread/pthread_atfork.c

## Purpose
This source file implements a small libc source unit in the listed subset.

## Important APIs/data structures
Functions defined here: `__fork_handler`, `pthread_atfork`; local macros/constants: `malloc`, `calloc`, `realloc`, `free`; struct types referenced: `atfork_funcs`; notable state fields touched include `h`, `next`, `prepare`, `prev`, `parent`, `child`.

## Control flow
lock-free sections rely on atomic operations and retry loops around shared integer state; loops handle retry, list traversal, parser scanning, or cleanup until the required state transition completes.

## Dependencies
headers: `pthread.h`, `errno.h`, `libc.h`, `lock.h`; internal/public callees referenced: `__fork_handler`, `pthread_atfork`; global musl libc state.

## Integration points
integrates with musl pthread/C11 thread headers and the internal pthread descriptor layout.

## Risks
concurrency ordering and lifetime rules are subtle because state may be shared with exiting or asynchronously cancelled threads; allocation and mapping failures must leave caller-visible state consistent.

## Test/build signals
build signal: this file should compile under musl’s normal per-architecture object rules with the included headers available; thread tests should exercise uncontended, contended, timed, cancellation, and process-shared variants where applicable.
