# Research: sources/rust/src/tools/miri/tests/native-lib/scalar_arguments.c

## Purpose

C side of Miri native-library fixture scalar_arguments.c. It exports ABI functions used by adjacent Rust tests to validate native calls, argument passing, pointer reads, pointer writes, and tracing behavior.

## Important APIs/Data Structures

- Data types declared here: `cenum`.
- C ABI/exported functions involved: `add_one_int`, `printer`, `test_stack_spill`, `get_unsigned_int`, `add_int16`, `add_short_to_long`, `add_float`, `u8_id`, `scalar_enum`.

## Control Flow

- The C fixture exposes exported functions that are loaded by Miri native-lib tests; each function performs a small ABI, memory, or pointer action and returns to Rust.
- Exported call sites include `add_one_int`, `printer`, `test_stack_spill`, `get_unsigned_int`, `add_int16`, `add_short_to_long`, `add_float`, `u8_id`, ...

## Dependencies

- C headers included: `stdio.h`, `stdint.h`.
- The `EXPORT` macro from the native-lib fixture controls symbol visibility for Rust-side dynamic lookup.
- Coupled to sibling native-lib C fixtures and compiletest support that builds/loads the shared object for Miri.

## Integration Points

- Integrated with the `tests/native-lib` shared-library harness; Rust declarations must match C fixture layout and symbol names exactly.

## Risks

- Rust/C layout drift, missing `repr(C)`, wrong signedness, or symbol visibility changes can turn a focused native-lib test into an ABI mismatch.

## Test/Build Signals

- The file is expected to pass when interpreted by the matching Miri test harness and target filters.
