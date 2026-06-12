# Research: sources/rust/src/tools/miri/tests/many-seeds/tls-leak.rs

## Purpose

Many-seeds Miri test for tls-leak.rs. It targets behavior that benefits from repeated scheduler/provenance seeds, usually around leaks, TLS, or synchronization cleanup.

## Important APIs/Data Structures

- Important local functions: `with_thread_local1`, `with_thread_local2`, `main`.
- Uses Rust thread-local storage declarations/destructors to verify TLS initialization and cleanup behavior.

## Control Flow

- Entry is `main`; it runs the local helper functions in file order and relies on assertions or expected panics for validation.
- It spawns Rust threads and uses joins, yields, or deliberate non-joins to exercise scheduling and cleanup behavior.
- Local functions visible in this file: `with_thread_local1`, `with_thread_local2`, `main`.

## Dependencies

- Rust imports include `use std::thread`.

## Integration Points

- Integrated into the many-seeds suite so scheduler variation can expose cleanup and synchronization regressions.

## Risks

- Risk is primarily semantic drift: small edits can change what the test proves even when it still compiles.

## Test/Build Signals

- The file is expected to pass when interpreted by the matching Miri test harness and target filters.
