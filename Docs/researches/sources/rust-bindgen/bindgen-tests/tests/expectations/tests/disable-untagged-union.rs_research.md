# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/disable-untagged-union.rs

## Purpose
Verifies representation of an untagged union as a struct with `__BindgenUnionField` placeholders when native union emission is disabled.

## Important APIs/Data Structures
- Structs: `__BindgenUnionField<T>`, `Foo`.
- Derive coverage includes `Debug`, `Default`, `Copy`, `Clone`.

## Control Flow
- There is no runtime algorithmic flow; the file is mostly type, constant, or module shape used as a snapshot expectation.

## Dependencies
- `std::os::raw` C ABI scalar types.
- `std::mem` layout assertions.
- `std::marker::PhantomData` for zero-sized placeholder fields.
- bindgen union-field placeholder helper.

## Integration Points
- Located under `bindgen-tests/tests/expectations/tests`, so it is consumed as the golden Rust output for the matching bindgen test case `disable-untagged-union.rs`.

## Risks
- Generated unsafe FFI methods assume valid pointers, initialized C++ objects, and ABI-compatible signatures.
- Union fields cannot enforce active-variant invariants, so trait derivation and defaults must remain conservative.
- Manual `Default` implementations must avoid invalid values for opaque, pointer, array, or C++ object fields.

## Test/Build Signals
- Source snapshot has 58 lines; report should be compared against this exact expectation file, not inferred from other tests.
- No `bindgen_test_layout_*` functions appear in this expectation.
- Derive attributes are a primary build signal; removing or adding a trait changes whether this fixture compiles.
