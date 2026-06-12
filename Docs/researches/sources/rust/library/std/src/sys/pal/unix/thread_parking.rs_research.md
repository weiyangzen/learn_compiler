# Research: sources/rust/library/std/src/sys/pal/unix/thread_parking.rs

## Purpose
This file implements id-based thread parking for NetBSD using `_lwp_park` and `_lwp_unpark`.

## Important APIs and Data Structures
It is compiled only on NetBSD. `ThreadId` is `lwpid_t`. Public functions are `current`, `park`, `park_timeout`, and `unpark`.

## Control Flow
`current` returns `_lwp_self()`. `park` calls `_lwp_park` without a timeout, passing the hint as an address-shaped value. `park_timeout` builds a `timespec` from `Duration`, saturating seconds, then parks using `CLOCK_MONOTONIC`. `unpark` calls `_lwp_unpark` with the target thread id and hint.

## Dependencies
The file depends on NetBSD libc `_lwp_*` functions, `CLOCK_MONOTONIC`, `timespec`, pointer helpers, and `Duration`.

## Integration Points
It backs standard thread parking on NetBSD when the platform uses thread-id-based parking.

## Risks
Hints are converted to pointer-shaped values without provenance. NetBSD mutates timeout structures on some versions, so the timeout must remain mutable. Errors from `_lwp_park` and `_lwp_unpark` are ignored.

## Test and Build Signals
No direct tests exist. NetBSD thread parking and synchronization tests provide coverage.
