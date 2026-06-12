# Research: sources/rust/src/tools/miri/tests/native-lib/pass/scalar_arguments.rs

## Purpose

Positive Miri native-library test for scalar_arguments.rs. It calls C fixture functions and asserts that supported ABI argument, return, pointer, and tracing behavior works.

## Important APIs/Data Structures

- Data types declared here: `CEnum`.
- Important local functions: `add_one_int`, `add_int16`, `test_stack_spill`, `add_short_to_long`, `get_unsigned_int`, `add_float`, `printer`, `scalar_enum`, `main`.
- C ABI/exported functions involved: `add_one_int`, `add_int16`, `test_stack_spill`, `add_short_to_long`, `get_unsigned_int`, `add_float`, `printer`, `scalar_enum`, `main`.

## Control Flow

- Entry is `main`; it runs the local helper functions in file order and relies on assertions or expected panics for validation.
- Rust declares C ABI functions, builds Rust-side arguments, calls them in unsafe blocks, and validates the post-call values or diagnostics.
- Local functions visible in this file: `add_one_int`, `add_int16`, `test_stack_spill`, `add_short_to_long`, `get_unsigned_int`, `add_float`, `printer`, `scalar_enum`, `main`.

## Dependencies

- Coupled to sibling native-lib C fixtures and compiletest support that builds/loads the shared object for Miri.

## Integration Points

- Integrated with the `tests/native-lib` shared-library harness; Rust declarations must match C fixture layout and symbol names exactly.

## Risks

- Contains unsafe code; pointer provenance, initialization, aliasing, and C ABI assumptions are part of what the test is exercising.
- Rust/C layout drift, missing `repr(C)`, wrong signedness, or symbol visibility changes can turn a focused native-lib test into an ABI mismatch.

## Test/Build Signals

- Revision/output baselines include `sources/rust/src/tools/miri/tests/native-lib/pass/scalar_arguments.stdout`.
- The file is expected to pass when interpreted by the matching Miri test harness and target filters.
- In-file validation points include `assert_eq!(add_one_int(1), 3);`; `assert_eq!(test_stack_spill(1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12), 78);`; `assert_eq!(add_int16(-1i16), 2i16);`; `assert_eq!(add_short_to_long(-1i16, 123456789123i64), 123456789122i64);`; `assert_eq!(get_unsigned_int(), (-10i32) as u32);`; `assert_eq!(add_float(1.0f32), 2.5f32);`; ...
