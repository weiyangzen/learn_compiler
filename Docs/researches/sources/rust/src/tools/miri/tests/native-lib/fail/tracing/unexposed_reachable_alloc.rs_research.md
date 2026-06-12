# Research: sources/rust/src/tools/miri/tests/native-lib/fail/tracing/unexposed_reachable_alloc.rs

## Purpose

Negative Miri native-library test for unexposed_reachable_alloc.rs. It intentionally crosses an unsupported or invalid native-call boundary and checks that Miri reports the expected error.

## Important APIs/Data Structures

- Important local functions: `do_one_deref`, `main`, `unexposed_reachable_alloc`.
- C ABI/exported functions involved: `do_one_deref`, `main`, `unexposed_reachable_alloc`.

## Control Flow

- Entry is `main`; it runs the local helper functions in file order and relies on assertions or expected panics for validation.
- Rust declares C ABI functions, builds Rust-side arguments, calls them in unsafe blocks, and validates the post-call values or diagnostics.
- Local functions visible in this file: `do_one_deref`, `main`, `unexposed_reachable_alloc`.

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

- Compiletest directives: `//@only-target: x86_64-unknown-linux-gnu i686-unknown-linux-gnu`; `//@compile-flags: -Zmiri-permissive-provenance -Zmiri-native-lib-enable-tracing`.
- Adjacent expected stderr file exists at `sources/rust/src/tools/miri/tests/native-lib/fail/tracing/unexposed_reachable_alloc.stderr`.
- Revision/output baselines include `sources/rust/src/tools/miri/tests/native-lib/fail/tracing/unexposed_reachable_alloc.stderr`.
- This is a negative UI-style Miri test whose success depends on the expected diagnostic being emitted.
- In-file validation points include `let _not_ok = *invalid; //~ ERROR: Undefined Behavior: memory access failed: attempting to access`.
