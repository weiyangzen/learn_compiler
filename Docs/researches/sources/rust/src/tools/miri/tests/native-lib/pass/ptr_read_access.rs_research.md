# Research: sources/rust/src/tools/miri/tests/native-lib/pass/ptr_read_access.rs

## Purpose

Positive Miri native-library test for ptr_read_access.rs. It calls C fixture functions and asserts that supported ABI argument, return, pointer, and tracing behavior works.

## Important APIs/Data Structures

- Shared/static state: `STATIC`: `Static`.
- Data types declared here: `Simple`, `Nested`, `Static`.
- Important local functions: `main`, `test_access_pointer`, `print_pointer`, `test_access_simple`, `access_simple`, `access_simple2`, `access_simple3`, `test_access_nested`, `access_nested`, `test_access_static`, `access_static`.
- C ABI/exported functions involved: `main`, `test_access_pointer`, `print_pointer`, `test_access_simple`, `access_simple`, `access_simple2`, `access_simple3`, `test_access_nested`, `access_nested`, `test_access_static`, `access_static`.

## Control Flow

- Entry is `main`; it runs the local helper functions in file order and relies on assertions or expected panics for validation.
- Rust declares C ABI functions, builds Rust-side arguments, calls them in unsafe blocks, and validates the post-call values or diagnostics.
- Local functions visible in this file: `main`, `test_access_pointer`, `print_pointer`, `test_access_simple`, `access_simple`, `access_simple2`, `access_simple3`, `test_access_nested`, `access_nested`, `test_access_static`, ...

## Dependencies

- Rust imports include `use std::ptr::NonNull`, `use std::ptr::NonNull`.
- Coupled to sibling native-lib C fixtures and compiletest support that builds/loads the shared object for Miri.

## Integration Points

- Integrated with the `tests/native-lib` shared-library harness; Rust declarations must match C fixture layout and symbol names exactly.
- Trace revisions exercise native-lib provenance exposure when `-Zmiri-native-lib-enable-tracing` is enabled.
- Compiletest directives at the top of the file select revisions, targets, flags, and stderr normalization for this integration point.

## Risks

- Contains unsafe code; pointer provenance, initialization, aliasing, and C ABI assumptions are part of what the test is exercising.
- Rust/C layout drift, missing `repr(C)`, wrong signedness, or symbol visibility changes can turn a focused native-lib test into an ABI mismatch.
- Pointer exposure/provenance behavior is intentional and fragile; permissive provenance flags or native tracing revisions are semantically relevant.
- Target gating is essential because OS APIs, errno values, and blocking semantics are not portable.

## Test/Build Signals

- Compiletest directives: `//@revisions: trace notrace`; `//@[trace] only-target: x86_64-unknown-linux-gnu i686-unknown-linux-gnu`; `//@[trace] compile-flags: -Zmiri-native-lib-enable-tracing`; `//@compile-flags: -Zmiri-permissive-provenance`.
- Revision/output baselines include `sources/rust/src/tools/miri/tests/native-lib/pass/ptr_read_access.notrace.stderr`, `sources/rust/src/tools/miri/tests/native-lib/pass/ptr_read_access.notrace.stdout`, `sources/rust/src/tools/miri/tests/native-lib/pass/ptr_read_access.trace.stderr`, `sources/rust/src/tools/miri/tests/native-lib/pass/ptr_read_access.trace.stdout`.
- The file is expected to pass when interpreted by the matching Miri test harness and target filters.
- In-file validation points include `assert_eq!(unsafe { access_simple(&simple) }, -42);`; `assert_eq!(unsafe { access_simple2(NonNull::from(&simple)) }, -42);`; `assert_eq!(unsafe { access_simple3(Some(NonNull::from(&simple))) }, -42);`; `assert_eq!(unsafe { access_nested(&nested_2) }, 97);`; `assert_eq!(unsafe { access_static(&STATIC) }, 9001);`.
