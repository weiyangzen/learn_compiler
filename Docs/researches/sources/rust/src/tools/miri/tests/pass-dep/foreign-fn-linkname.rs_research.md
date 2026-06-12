# Research: sources/rust/src/tools/miri/tests/pass-dep/foreign-fn-linkname.rs

## Purpose

Platform-dependent Miri pass test for foreign-fn-linkname.rs. It validates host or libc-linked behavior that is outside the pure Rust interpreter surface.

## Important APIs/Data Structures

- Important local functions: `my_strlen`, `strlen`, `main`.
- C ABI/exported functions involved: `my_strlen`, `strlen`, `main`.
- libc APIs/constants referenced: `my_strlen`.

## Control Flow

- Entry is `main`; it runs the local helper functions in file order and relies on assertions or expected panics for validation.
- Rust declares C ABI functions, builds Rust-side arguments, calls them in unsafe blocks, and validates the post-call values or diagnostics.
- The flow is a sequence of direct OS/libc calls with assertions after each return value, errno/status code, or side effect.
- Local functions visible in this file: `my_strlen`, `strlen`, `main`.

## Dependencies

- Rust imports include `use std::ffi::CString`, `use libc::{c_char, size_t}`.
- Relies on platform-dependent Miri shims and target filters; behavior can differ by OS, descriptor model, or isolation mode.

## Integration Points

- The integration point is the Miri compiletest harness entry for this exact file path.

## Risks

- Contains unsafe code; pointer provenance, initialization, aliasing, and C ABI assumptions are part of what the test is exercising.

## Test/Build Signals

- The file is expected to pass when interpreted by the matching Miri test harness and target filters.
- In-file validation points include `assert_eq!(len, 4);`.
