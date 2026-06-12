# Research: sources/rust/src/tools/miri/tests/native-lib/fail/private_function.rs

## Purpose

Negative Miri native-library test for private_function.rs. It intentionally crosses an unsupported or invalid native-call boundary and checks that Miri reports the expected error.

## Important APIs/Data Structures

- Important local functions: `not_exported`, `main`.
- C ABI/exported functions involved: `not_exported`, `main`.

## Control Flow

- Entry is `main`; it runs the local helper functions in file order and relies on assertions or expected panics for validation.
- Rust declares C ABI functions, builds Rust-side arguments, calls them in unsafe blocks, and validates the post-call values or diagnostics.
- Local functions visible in this file: `not_exported`, `main`.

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

- Compiletest directives: `//@ignore-target: windows wasm`; `//@only-on-host`; `//@normalize-stderr-test: "OS `.*`" -> "$$OS"`.
- Adjacent expected stderr file exists at `sources/rust/src/tools/miri/tests/native-lib/fail/private_function.stderr`.
- Revision/output baselines include `sources/rust/src/tools/miri/tests/native-lib/fail/private_function.stderr`.
- This is a negative UI-style Miri test whose success depends on the expected diagnostic being emitted.
- In-file validation points include `not_exported(); //~ ERROR: unsupported operation: can't call foreign function `not_exported``.
