# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/derive-hash-struct-with-incomplete-array.rs

## Purpose
Checks derive behavior for structs with flexible/incomplete array members represented by `__IncompleteArrayField`.

## Important APIs/Data Structures
- Structs: `__IncompleteArrayField<T>`, `test`, `test2`, `test3`.
- Public functions/methods include `as_ptr`, `as_mut_ptr`, `as_slice`, `as_mut_slice`.
- Derive coverage includes `Default`, `Debug`.

## Control Flow
- There is no runtime algorithmic flow; the file is mostly type, constant, or module shape used as a snapshot expectation.

## Dependencies
- `std::os::raw` C ABI scalar types.
- `std::mem` layout assertions.
- `std::marker::PhantomData` for zero-sized placeholder fields.
- bindgen incomplete array helper.

## Integration Points
- Located under `bindgen-tests/tests/expectations/tests`, so it is consumed as the golden Rust output for the matching bindgen test case `derive-hash-struct-with-incomplete-array.rs`.

## Risks
- Generated unsafe FFI methods assume valid pointers, initialized C++ objects, and ABI-compatible signatures.

## Test/Build Signals
- Source snapshot has 80 lines; report should be compared against this exact expectation file, not inferred from other tests.
- No `bindgen_test_layout_*` functions appear in this expectation.
- Derive attributes are a primary build signal; removing or adding a trait changes whether this fixture compiles.
