# Research: sources/rust/src/tools/miri/tests/native-lib/fail/pass_struct_expose_only_range.rs

## Purpose

Negative Miri native-library test for pass_struct_expose_only_range.rs. It intentionally crosses an unsupported or invalid native-call boundary and checks that Miri reports the expected error.

## Important APIs/Data Structures

- Data types declared here: `HasPointer`.
- Important local functions: `access_struct_ptr`, `main`.
- C ABI/exported functions involved: `access_struct_ptr`, `main`.

## Control Flow

- Entry is `main`; it runs the local helper functions in file order and relies on assertions or expected panics for validation.
- Rust declares C ABI functions, builds Rust-side arguments, calls them in unsafe blocks, and validates the post-call values or diagnostics.
- Local functions visible in this file: `access_struct_ptr`, `main`.

## Dependencies

- Coupled to sibling native-lib C fixtures and compiletest support that builds/loads the shared object for Miri.

## Integration Points

- Integrated with the `tests/native-lib` shared-library harness; Rust declarations must match C fixture layout and symbol names exactly.
- Compiletest directives at the top of the file select revisions, targets, flags, and stderr normalization for this integration point.

## Risks

- Contains unsafe code; pointer provenance, initialization, aliasing, and C ABI assumptions are part of what the test is exercising.
- Rust/C layout drift, missing `repr(C)`, wrong signedness, or symbol visibility changes can turn a focused native-lib test into an ABI mismatch.
- Pointer exposure/provenance behavior is intentional and fragile; permissive provenance flags or native tracing revisions are semantically relevant.
- The expected failure mode is the test contract; changing the operation may require updating stderr baselines or error annotations.

## Test/Build Signals

- Compiletest directives: `//@compile-flags: -Zmiri-permissive-provenance`.
- Adjacent expected stderr file exists at `sources/rust/src/tools/miri/tests/native-lib/fail/pass_struct_expose_only_range.stderr`.
- Revision/output baselines include `sources/rust/src/tools/miri/tests/native-lib/fail/pass_struct_expose_only_range.stderr`.
- This is a negative UI-style Miri test whose success depends on the expected diagnostic being emitted.
- In-file validation points include `assert_eq!(r, 1);`; `let _val = *std::ptr::with_exposed_provenance::<u8>(structs[0].ptr.addr()); //~ ERROR: memory access failed`.
