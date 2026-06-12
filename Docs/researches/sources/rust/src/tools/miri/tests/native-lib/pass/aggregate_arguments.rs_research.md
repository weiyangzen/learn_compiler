# Research: sources/rust/src/tools/miri/tests/native-lib/pass/aggregate_arguments.rs

## Purpose

Positive Miri native-library test for aggregate_arguments.rs. It calls C fixture functions and asserts that supported ABI argument, return, pointer, and tracing behavior works.

## Important APIs/Data Structures

- Data types declared here: `PassMe`, `ComplexStruct`, `Part1`, `Part2`.
- Important local functions: `main`, `test_pass_struct`, `pass_struct`, `test_return_struct`, `return_struct`, `test_pass_struct_complex`, `pass_struct_complex`.
- C ABI/exported functions involved: `main`, `test_pass_struct`, `pass_struct`, `test_return_struct`, `return_struct`, `test_pass_struct_complex`, `pass_struct_complex`.

## Control Flow

- Entry is `main`; it runs the local helper functions in file order and relies on assertions or expected panics for validation.
- Rust declares C ABI functions, builds Rust-side arguments, calls them in unsafe blocks, and validates the post-call values or diagnostics.
- Local functions visible in this file: `main`, `test_pass_struct`, `pass_struct`, `test_return_struct`, `return_struct`, `test_pass_struct_complex`, `pass_struct_complex`.

## Dependencies

- Coupled to sibling native-lib C fixtures and compiletest support that builds/loads the shared object for Miri.

## Integration Points

- Integrated with the `tests/native-lib` shared-library harness; Rust declarations must match C fixture layout and symbol names exactly.

## Risks

- Contains unsafe code; pointer provenance, initialization, aliasing, and C ABI assumptions are part of what the test is exercising.
- Rust/C layout drift, missing `repr(C)`, wrong signedness, or symbol visibility changes can turn a focused native-lib test into an ABI mismatch.

## Test/Build Signals

- The file is expected to pass when interpreted by the matching Miri test harness and target filters.
- In-file validation points include `assert_eq!(unsafe { pass_struct(pass_me) }, 42 + 1337);`; `assert_eq!(pass_me.value, 1);`; `assert_eq!(pass_me.other_value, 2);`; `assert_eq!(unsafe { pass_struct_complex(complex, high, low, bits) }, 0);`.
