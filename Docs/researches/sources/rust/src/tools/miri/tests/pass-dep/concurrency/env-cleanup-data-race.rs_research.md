# Research: sources/rust/src/tools/miri/tests/pass-dep/concurrency/env-cleanup-data-race.rs

## Purpose

Platform-dependent Miri concurrency test for env-cleanup-data-race.rs. It covers OS synchronization or thread lifecycle APIs that require target-specific shims and deterministic scheduling checks.

## Important APIs/Data Structures

- Important local functions: `main`.
- libc APIs/constants referenced: `getenv`.

## Control Flow

- Entry is `main`; it runs the local helper functions in file order and relies on assertions or expected panics for validation.
- It spawns Rust threads and uses joins, yields, or deliberate non-joins to exercise scheduling and cleanup behavior.
- The flow is a sequence of direct OS/libc calls with assertions after each return value, errno/status code, or side effect.
- Local functions visible in this file: `main`.

## Dependencies

- Rust imports include `use std::ffi::CStr`, `use std::thread`.
- Relies on platform-dependent Miri shims and target filters; behavior can differ by OS, descriptor model, or isolation mode.

## Integration Points

- Integrated as a target-gated pass-dep concurrency test; it validates interpreter support for OS thread and synchronization shims.
- Compiletest directives at the top of the file select revisions, targets, flags, and stderr normalization for this integration point.

## Risks

- Contains unsafe code; pointer provenance, initialization, aliasing, and C ABI assumptions are part of what the test is exercising.
- Target gating is essential because OS APIs, errno values, and blocking semantics are not portable.
- Isolation is disabled for this test, so host interaction assumptions must remain narrow and deterministic.

## Test/Build Signals

- Compiletest directives: `//@compile-flags: -Zmiri-disable-isolation -Zmiri-deterministic-concurrency`; `//@ignore-target: windows # No libc env support on Windows`.
- The file is expected to pass when interpreted by the matching Miri test harness and target filters.
- In-file validation points include `panic!("null");`.
