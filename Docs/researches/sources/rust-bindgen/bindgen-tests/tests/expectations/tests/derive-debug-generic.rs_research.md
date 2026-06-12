# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/derive-debug-generic.rs

## Purpose
Verifies that a generic generated struct can derive `Debug` while keeping its `Default` implementation generic-safe.

## Important APIs/Data Structures
- Structs: `Generic<T>`.
- Derive coverage includes `Debug`.

## Control Flow
- There is no runtime algorithmic flow; the file is mostly type, constant, or module shape used as a snapshot expectation.

## Dependencies
- `std::mem` layout assertions.
- `std::ptr` raw pointer helpers.
- `std::marker::PhantomData` for zero-sized placeholder fields.

## Integration Points
- Located under `bindgen-tests/tests/expectations/tests`, so it is consumed as the golden Rust output for the matching bindgen test case `derive-debug-generic.rs`.

## Risks
- Generated unsafe FFI methods assume valid pointers, initialized C++ objects, and ABI-compatible signatures.

## Test/Build Signals
- Source snapshot has 16 lines; report should be compared against this exact expectation file, not inferred from other tests.
- No `bindgen_test_layout_*` functions appear in this expectation.
- Derive attributes are a primary build signal; removing or adding a trait changes whether this fixture compiles.
