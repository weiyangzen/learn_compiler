# Research: sources/rust/src/tools/miri/tests/native-lib/pass/ptr_write_access.rs

## Purpose

Positive Miri native-library test for ptr_write_access.rs. It calls C fixture functions and asserts that supported ABI argument, return, pointer, and tracing behavior works.

## Important APIs/Data Structures

- Shared/static state: `INNER`: `MaybeUninit<i32>`; `STATIC`: `SyncPtr`.
- Data types declared here: `SyncPtr`, `Tuple`, `Triple`.
- Important local functions: `main`, `test_increment_int`, `increment_int`, `test_init_int`, `init_int`, `test_init_array`, `init_array`, `test_init_static_inner`, `init_static_inner`, `test_exposed`, `ignore_ptr`, `test_swap_ptr`, ...
- C ABI/exported functions involved: `main`, `test_increment_int`, `increment_int`, `test_init_int`, `init_int`, `test_init_array`, `init_array`, `test_init_static_inner`, `init_static_inner`, `test_exposed`, `ignore_ptr`, `test_swap_ptr`, ...
- Uses `MaybeUninit` to build intentionally partial or low-level ABI inputs without immediate Rust initialization.

## Control Flow

- Entry is `main`; it runs the local helper functions in file order and relies on assertions or expected panics for validation.
- Rust declares C ABI functions, builds Rust-side arguments, calls them in unsafe blocks, and validates the post-call values or diagnostics.
- Local functions visible in this file: `main`, `test_increment_int`, `increment_int`, `test_init_int`, `init_int`, `test_init_array`, `init_array`, `test_init_static_inner`, `init_static_inner`, `test_exposed`, ...

## Dependencies

- Rust imports include `use std::mem::MaybeUninit`, `use std::ptr`.
- Coupled to sibling native-lib C fixtures and compiletest support that builds/loads the shared object for Miri.

## Integration Points

- Integrated with the `tests/native-lib` shared-library harness; Rust declarations must match C fixture layout and symbol names exactly.
- Trace revisions exercise native-lib provenance exposure when `-Zmiri-native-lib-enable-tracing` is enabled.
- Compiletest directives at the top of the file select revisions, targets, flags, and stderr normalization for this integration point.

## Risks

- Contains unsafe code; pointer provenance, initialization, aliasing, and C ABI assumptions are part of what the test is exercising.
- Uses `static mut` shared state; correctness depends on the modeled synchronization and the test harness controlling interleavings.
- Rust/C layout drift, missing `repr(C)`, wrong signedness, or symbol visibility changes can turn a focused native-lib test into an ABI mismatch.
- Pointer exposure/provenance behavior is intentional and fragile; permissive provenance flags or native tracing revisions are semantically relevant.
- Target gating is essential because OS APIs, errno values, and blocking semantics are not portable.

## Test/Build Signals

- Compiletest directives: `//@revisions: trace notrace`; `//@[trace] only-target: x86_64-unknown-linux-gnu i686-unknown-linux-gnu`; `//@[trace] compile-flags: -Zmiri-native-lib-enable-tracing`; `//@compile-flags: -Zmiri-permissive-provenance`.
- Revision/output baselines include `sources/rust/src/tools/miri/tests/native-lib/pass/ptr_write_access.notrace.stderr`, `sources/rust/src/tools/miri/tests/native-lib/pass/ptr_write_access.trace.stderr`.
- The file is expected to pass when interpreted by the matching Miri test harness and target filters.
- In-file validation points include `assert_eq!(x, 12);`; `assert_eq!(x, val);`; `assert_eq!(array, [val; LEN]);`; `assert_eq!(inner, val);`; `assert_eq!(unsafe { *(p as *const i32) }, x);`; `assert_eq!(unsafe { *ptr1 }, x);`; ...
