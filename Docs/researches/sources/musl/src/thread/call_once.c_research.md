# Research: sources/musl/src/thread/call_once.c

## Purpose
This source file implements the C11 `call_once` entry point by forwarding to musl pthread one-time initialization.

## Important APIs/data structures
Functions defined here: `call_once`; notable state fields touched include `h`.

## Control flow
the file is mostly a straight-through wrapper: validate inputs, delegate to the internal helper or syscall, and return the musl/POSIX result.

## Dependencies
headers: `threads.h`, `pthread.h`; internal/public callees referenced: `__pthread_once`.

## Integration points
integrates with musl pthread/C11 thread headers and the internal pthread descriptor layout.

## Risks
concurrency ordering and lifetime rules are subtle because state may be shared with exiting or asynchronously cancelled threads.

## Test/build signals
build signal: this file should compile under musl’s normal per-architecture object rules with the included headers available; thread tests should exercise uncontended, contended, timed, cancellation, and process-shared variants where applicable.
