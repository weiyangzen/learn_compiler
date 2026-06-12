# Research: sources/musl/src/thread/clone.c

## Purpose
This source file provides musl’s generic C wrapper for the architecture `__clone` primitive.

## Important APIs/data structures
Functions defined here: `__clone`; notable state fields touched include `h`.

## Control flow
thread creation paths prepare attributes, stack/TLS metadata, signal masks, and then enter the architecture clone trampoline.

## Dependencies
headers: `errno.h`, `pthread_impl.h`; internal/public callees referenced: `__clone`.

## Integration points
integrates with musl pthread/C11 thread headers and the internal pthread descriptor layout.

## Risks
concurrency ordering and lifetime rules are subtle because state may be shared with exiting or asynchronously cancelled threads.

## Test/build signals
build signal: this file should compile under musl’s normal per-architecture object rules with the included headers available; thread tests should exercise uncontended, contended, timed, cancellation, and process-shared variants where applicable.
