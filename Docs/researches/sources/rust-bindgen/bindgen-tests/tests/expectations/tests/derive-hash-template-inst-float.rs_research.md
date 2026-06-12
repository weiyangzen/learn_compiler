# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/derive-hash-template-inst-float.rs

## Purpose
Documents hash-derive suppression around floating-point fields or template instantiations, since floats do not implement `Hash`/`Eq`/`Ord`.

## Important APIs/Data Structures
- Structs: `foo<T>`, `IntStr`, `FloatStr`.
- Derive coverage includes `Debug`, `Copy`, `Clone`, `Hash`, `PartialOrd`, `Ord`, `PartialEq`, `Eq`.

## Control Flow
- Default construction is explicit where derive is unavailable, using zeroed arrays, null pointers, or defaulted helper fields as appropriate.

## Dependencies
- `std::os::raw` C ABI scalar types.
- `std::mem` layout assertions.
- `std::ptr` raw pointer helpers.
- `std::marker::PhantomData` for zero-sized placeholder fields.

## Integration Points
- Located under `bindgen-tests/tests/expectations/tests`, so it is consumed as the golden Rust output for the matching bindgen test case `derive-hash-template-inst-float.rs`.

## Risks
- Generated unsafe FFI methods assume valid pointers, initialized C++ objects, and ABI-compatible signatures.
- Floating-point fields block `Hash`, `Eq`, and `Ord` derives; accidentally deriving them would make the expectation uncompilable.

## Test/Build Signals
- Source snapshot has 77 lines; report should be compared against this exact expectation file, not inferred from other tests.
- No `bindgen_test_layout_*` functions appear in this expectation.
- Derive attributes are a primary build signal; removing or adding a trait changes whether this fixture compiles.
