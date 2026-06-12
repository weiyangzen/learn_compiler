# Research: sources/rust/src/tools/miri/tests/native-lib/fail/uninit_struct.rs

## Purpose

Negative Miri native-library test for uninit_struct.rs. It intentionally crosses an unsupported or invalid native-call boundary and checks that Miri reports the expected error.

## Important APIs/Data Structures

- Data types declared here: `ComplexStruct`, `Part1`, `Part2`.
- Important local functions: `pass_struct_complex`, `main`.
- C ABI/exported functions involved: `pass_struct_complex`, `main`.
- Uses `MaybeUninit` to build intentionally partial or low-level ABI inputs without immediate Rust initialization.

## Control Flow

- Entry is `main`; it runs the local helper functions in file order and relies on assertions or expected panics for validation.
- Rust declares C ABI functions, builds Rust-side arguments, calls them in unsafe blocks, and validates the post-call values or diagnostics.
- Local functions visible in this file: `pass_struct_complex`, `main`.

## Dependencies

- Coupled to sibling native-lib C fixtures and compiletest support that builds/loads the shared object for Miri.

## Integration Points

- Integrated with the `tests/native-lib` shared-library harness; Rust declarations must match C fixture layout and symbol names exactly.

## Risks

- Contains unsafe code; pointer provenance, initialization, aliasing, and C ABI assumptions are part of what the test is exercising.
- Rust/C layout drift, missing `repr(C)`, wrong signedness, or symbol visibility changes can turn a focused native-lib test into an ABI mismatch.
- The expected failure mode is the test contract; changing the operation may require updating stderr baselines or error annotations.

## Test/Build Signals

- Adjacent expected stderr file exists at `sources/rust/src/tools/miri/tests/native-lib/fail/uninit_struct.stderr`.
- Revision/output baselines include `sources/rust/src/tools/miri/tests/native-lib/fail/uninit_struct.stderr`.
- This is a negative UI-style Miri test whose success depends on the expected diagnostic being emitted.
- In-file validation points include `unsafe { pass_struct_complex(*arg.as_ptr(), 0, 0, 0) }; //~ ERROR: Undefined Behavior: constructing invalid value`.
