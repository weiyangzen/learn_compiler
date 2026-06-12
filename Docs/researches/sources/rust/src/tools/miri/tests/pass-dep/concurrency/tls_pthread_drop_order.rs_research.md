# Research: sources/rust/src/tools/miri/tests/pass-dep/concurrency/tls_pthread_drop_order.rs

## Purpose

Platform-dependent Miri concurrency test for tls_pthread_drop_order.rs. It covers OS synchronization or thread lifecycle APIs that require target-specific shims and deterministic scheduling checks.

## Important APIs/Data Structures

- Shared/static state: `RECORD`: `usize`; `KEYS`: `[Key`; `GLOBALS`: `[u64`; `CANARY`: `*mut u64`.
- Important local functions: `create`, `set`, `record`, `dtor`, `main`.
- C ABI/exported functions involved: `record`, `main`.
- Uses Rust thread-local storage declarations/destructors to verify TLS initialization and cleanup behavior.
- libc APIs/constants referenced: `pthread_key_t`, `pthread_key_create`, `pthread_setspecific`.

## Control Flow

- Entry is `main`; it runs the local helper functions in file order and relies on assertions or expected panics for validation.
- Rust declares C ABI functions, builds Rust-side arguments, calls them in unsafe blocks, and validates the post-call values or diagnostics.
- The flow is a sequence of direct OS/libc calls with assertions after each return value, errno/status code, or side effect.
- Local functions visible in this file: `create`, `set`, `record`, `dtor`, `main`.

## Dependencies

- Rust imports include `use std::{mem, ptr}`.
- Relies on platform-dependent Miri shims and target filters; behavior can differ by OS, descriptor model, or isolation mode.

## Integration Points

- Integrated as a target-gated pass-dep concurrency test; it validates interpreter support for OS thread and synchronization shims.
- Compiletest directives at the top of the file select revisions, targets, flags, and stderr normalization for this integration point.

## Risks

- Contains unsafe code; pointer provenance, initialization, aliasing, and C ABI assumptions are part of what the test is exercising.
- Uses `static mut` shared state; correctness depends on the modeled synchronization and the test harness controlling interleavings.
- Target gating is essential because OS APIs, errno values, and blocking semantics are not portable.

## Test/Build Signals

- Compiletest directives: `//@ignore-target: windows # No pthreads on Windows`.
- The file is expected to pass when interpreted by the matching Miri test harness and target filters.
- In-file validation points include `assert_eq!(libc::pthread_key_create(&mut key, mem::transmute(dtor)), 0);`; `assert_eq!(r, 0);`; `assert!(r < 10);`; `assert!(CANARY != ptr::null_mut()); // make sure we do not get run too often`.
