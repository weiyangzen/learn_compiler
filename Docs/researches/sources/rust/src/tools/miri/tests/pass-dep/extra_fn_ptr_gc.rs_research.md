# Research: sources/rust/src/tools/miri/tests/pass-dep/extra_fn_ptr_gc.rs

## Purpose

Platform-dependent Miri pass test for extra_fn_ptr_gc.rs. It validates host or libc-linked behavior that is outside the pure Rust interpreter surface.

## Important APIs/Data Structures

- Important local functions: `main`.
- C ABI/exported functions involved: `main`.
- libc APIs/constants referenced: `size_t`, `c_int`, `dlsym`, `RTLD_DEFAULT`, `c_void`.

## Control Flow

- Entry is `main`; it runs the local helper functions in file order and relies on assertions or expected panics for validation.
- Rust declares C ABI functions, builds Rust-side arguments, calls them in unsafe blocks, and validates the post-call values or diagnostics.
- The flow is a sequence of direct OS/libc calls with assertions after each return value, errno/status code, or side effect.
- Local functions visible in this file: `main`.

## Dependencies

- Depends on the local Miri test utility module for helper shims such as `miri_genmc_assume`.
- Relies on platform-dependent Miri shims and target filters; behavior can differ by OS, descriptor model, or isolation mode.

## Integration Points

- Compiletest directives at the top of the file select revisions, targets, flags, and stderr normalization for this integration point.

## Risks

- Contains unsafe code; pointer provenance, initialization, aliasing, and C ABI assumptions are part of what the test is exercising.
- Pointer exposure/provenance behavior is intentional and fragile; permissive provenance flags or native tracing revisions are semantically relevant.
- Target gating is essential because OS APIs, errno values, and blocking semantics are not portable.

## Test/Build Signals

- Compiletest directives: `//@ignore-target: windows # No `dlsym` on Windows`; `//@compile-flags: -Zmiri-permissive-provenance`.
- The file is expected to pass when interpreted by the matching Miri test harness and target filters.
