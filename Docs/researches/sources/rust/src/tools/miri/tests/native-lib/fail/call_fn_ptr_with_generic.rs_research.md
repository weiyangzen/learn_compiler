# Research: sources/rust/src/tools/miri/tests/native-lib/fail/call_fn_ptr_with_generic.rs

## Purpose

Negative Miri native-library test for call_fn_ptr_with_generic.rs. It intentionally crosses an unsupported or invalid native-call boundary and checks that Miri reports the expected error.

## Important APIs/Data Structures

- Important local functions: `main`, `pass_fn_ptr`, `call_fn_ptr`, `id`, `pass_via_id_fn_ptr`.
- C ABI/exported functions involved: `main`, `pass_fn_ptr`, `call_fn_ptr`.

## Control Flow

- Entry is `main`; it runs the local helper functions in file order and relies on assertions or expected panics for validation.
- Rust declares C ABI functions, builds Rust-side arguments, calls them in unsafe blocks, and validates the post-call values or diagnostics.
- Local functions visible in this file: `main`, `pass_fn_ptr`, `call_fn_ptr`, `id`, `pass_via_id_fn_ptr`.

## Dependencies

- Coupled to sibling native-lib C fixtures and compiletest support that builds/loads the shared object for Miri.

## Integration Points

- Integrated with the `tests/native-lib` shared-library harness; Rust declarations must match C fixture layout and symbol names exactly.
- Trace revisions exercise native-lib provenance exposure when `-Zmiri-native-lib-enable-tracing` is enabled.
- Compiletest directives at the top of the file select revisions, targets, flags, and stderr normalization for this integration point.

## Risks

- Contains unsafe code; pointer provenance, initialization, aliasing, and C ABI assumptions are part of what the test is exercising.
- Rust/C layout drift, missing `repr(C)`, wrong signedness, or symbol visibility changes can turn a focused native-lib test into an ABI mismatch.
- Pointer exposure/provenance behavior is intentional and fragile; permissive provenance flags or native tracing revisions are semantically relevant.
- The expected failure mode is the test contract; changing the operation may require updating stderr baselines or error annotations.
- Target gating is essential because OS APIs, errno values, and blocking semantics are not portable.

## Test/Build Signals

- Compiletest directives: `//@revisions: trace notrace`; `//@[trace] only-target: x86_64-unknown-linux-gnu i686-unknown-linux-gnu`; `//@[trace] compile-flags: -Zmiri-native-lib-enable-tracing`; `//@compile-flags: -Zmiri-permissive-provenance`.
- Revision/output baselines include `sources/rust/src/tools/miri/tests/native-lib/fail/call_fn_ptr_with_generic.notrace.stderr`, `sources/rust/src/tools/miri/tests/native-lib/fail/call_fn_ptr_with_generic.trace.stderr`.
- This is a negative UI-style Miri test whose success depends on the expected diagnostic being emitted.
- In-file validation points include `call_fn_ptr(id::<i32>); //~ ERROR: unsupported operation: calling a function pointer through the FFI boundary`.
