# Research: sources/rust/src/tools/miri/tests/native-lib/aggregate_arguments.c

## Purpose

C side of Miri native-library fixture aggregate_arguments.c. It exports ABI functions used by adjacent Rust tests to validate native calls, argument passing, pointer reads, pointer writes, and tracing behavior.

## Important APIs/Data Structures

- Data types declared here: `HasPointer`, `PassMe`, `Part1`, `Part2`, `ComplexStruct`.
- C ABI/exported functions involved: `access_struct_ptr`, `pass_struct`, `return_struct`, `pass_struct_complex`.

## Control Flow

- The C fixture exposes exported functions that are loaded by Miri native-lib tests; each function performs a small ABI, memory, or pointer action and returns to Rust.
- Exported call sites include `access_struct_ptr`, `pass_struct`, `return_struct`, `pass_struct_complex`.

## Dependencies

- C headers included: `stdint.h`.
- The `EXPORT` macro from the native-lib fixture controls symbol visibility for Rust-side dynamic lookup.
- Coupled to sibling native-lib C fixtures and compiletest support that builds/loads the shared object for Miri.

## Integration Points

- Integrated with the `tests/native-lib` shared-library harness; Rust declarations must match C fixture layout and symbol names exactly.

## Risks

- Rust/C layout drift, missing `repr(C)`, wrong signedness, or symbol visibility changes can turn a focused native-lib test into an ABI mismatch.

## Test/Build Signals

- The file is expected to pass when interpreted by the matching Miri test harness and target filters.
