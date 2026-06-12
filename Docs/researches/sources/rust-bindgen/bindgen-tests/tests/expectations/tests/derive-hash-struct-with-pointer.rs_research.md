# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/derive-hash-struct-with-pointer.rs

## Purpose
Verifies `Hash`/ordering/equality derivation for structs containing raw pointer fields with const and mut pointee combinations.

## Important APIs/Data Structures
- Structs: `ConstPtrMutObj`, `MutPtrMutObj`, `MutPtrConstObj`, `ConstPtrConstObj`.
- Derive coverage includes `Debug`, `Copy`, `Clone`, `Hash`, `PartialOrd`, `Ord`, `PartialEq`, `Eq`.

## Control Flow
- Default construction is explicit where derive is unavailable, using zeroed arrays, null pointers, or defaulted helper fields as appropriate.

## Dependencies
- `std::os::raw` C ABI scalar types.
- `std::mem` layout assertions.
- `std::ptr` raw pointer helpers.

## Integration Points
- Located under `bindgen-tests/tests/expectations/tests`, so it is consumed as the golden Rust output for the matching bindgen test case `derive-hash-struct-with-pointer.rs`.

## Risks
- Generated unsafe FFI methods assume valid pointers, initialized C++ objects, and ABI-compatible signatures.

## Test/Build Signals
- Source snapshot has 92 lines; report should be compared against this exact expectation file, not inferred from other tests.
- No `bindgen_test_layout_*` functions appear in this expectation.
- Derive attributes are a primary build signal; removing or adding a trait changes whether this fixture compiles.
