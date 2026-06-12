# Research: sources/rust/src/tools/miri/tests/native-lib/fail/struct_not_extern_c.rs

## Purpose

Negative Miri native-library test for struct_not_extern_c.rs. It intentionally crosses an unsupported or invalid native-call boundary and checks that Miri reports the expected error.

## Important APIs/Data Structures

- Data types declared here: `PassMe`.
- Important local functions: `pass_struct`, `main`.
- C ABI/exported functions involved: `pass_struct`, `main`.

## Control Flow

- Entry is `main`; it runs the local helper functions in file order and relies on assertions or expected panics for validation.
- Rust declares C ABI functions, builds Rust-side arguments, calls them in unsafe blocks, and validates the post-call values or diagnostics.
- Local functions visible in this file: `pass_struct`, `main`.

## Dependencies

- Coupled to sibling native-lib C fixtures and compiletest support that builds/loads the shared object for Miri.

## Integration Points

- Integrated with the `tests/native-lib` shared-library harness; Rust declarations must match C fixture layout and symbol names exactly.
- Compiletest directives at the top of the file select revisions, targets, flags, and stderr normalization for this integration point.

## Risks

- Contains unsafe code; pointer provenance, initialization, aliasing, and C ABI assumptions are part of what the test is exercising.
- Rust/C layout drift, missing `repr(C)`, wrong signedness, or symbol visibility changes can turn a focused native-lib test into an ABI mismatch.
- The expected failure mode is the test contract; changing the operation may require updating stderr baselines or error annotations.
- Target gating is essential because OS APIs, errno values, and blocking semantics are not portable.

## Test/Build Signals

- Compiletest directives: `//@ignore-target: windows wasm`; `//@only-on-host`.
- Adjacent expected stderr file exists at `sources/rust/src/tools/miri/tests/native-lib/fail/struct_not_extern_c.stderr`.
- Revision/output baselines include `sources/rust/src/tools/miri/tests/native-lib/fail/struct_not_extern_c.stderr`.
- This is a negative UI-style Miri test whose success depends on the expected diagnostic being emitted.
- In-file validation points include `unsafe { pass_struct(pass_me) }; //~ ERROR: unsupported operation: unsupported argument type for native call`.
