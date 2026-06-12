# Research: sources/rust/src/tools/miri/tests/many-seeds/reentrant-lock.rs

## Purpose

Many-seeds Miri test for reentrant-lock.rs. It targets behavior that benefits from repeated scheduler/provenance seeds, usually around leaks, TLS, or synchronization cleanup.

## Important APIs/Data Structures

- Shared/static state: `LOCK`: `ReentrantLock<Cell<i32>>`.
- Important local functions: `main`.
- Uses unstable `std::sync::ReentrantLock` with `Cell` interior mutation under repeated scheduler seeds.

## Control Flow

- Entry is `main`; it runs the local helper functions in file order and relies on assertions or expected panics for validation.
- It spawns Rust threads and uses joins, yields, or deliberate non-joins to exercise scheduling and cleanup behavior.
- Local functions visible in this file: `main`.

## Dependencies

- Rust imports include `use std::cell::Cell`, `use std::sync::ReentrantLock`, `use std::thread`.

## Integration Points

- Integrated into the many-seeds suite so scheduler variation can expose cleanup and synchronization regressions.

## Risks

- Risk is primarily semantic drift: small edits can change what the test proves even when it still compiles.

## Test/Build Signals

- The file is expected to pass when interpreted by the matching Miri test harness and target filters.
