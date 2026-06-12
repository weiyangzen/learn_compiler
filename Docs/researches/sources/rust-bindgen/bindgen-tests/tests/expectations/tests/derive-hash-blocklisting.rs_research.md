# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/derive-hash-blocklisting.rs

## Purpose
Exercises hash derive blocklisting and propagation through allowlisted wrappers.

## Important APIs/Data Structures
- Structs: `Blocklisted<T>`, `AllowlistedOne`, `AllowlistedTwo`.
- Derive coverage includes `Debug`, `Hash`, `Copy`, `Clone`, `PartialEq`, `Eq`.

## Control Flow
- Default construction is explicit where derive is unavailable, using zeroed arrays, null pointers, or defaulted helper fields as appropriate.

## Dependencies
- `std::os::raw` C ABI scalar types.
- `std::mem` layout assertions.
- `std::ptr` raw pointer helpers.
- `std::marker::PhantomData` for zero-sized placeholder fields.

## Integration Points
- Located under `bindgen-tests/tests/expectations/tests`, so it is consumed as the golden Rust output for the matching bindgen test case `derive-hash-blocklisting.rs`.

## Risks
- Generated unsafe FFI methods assume valid pointers, initialized C++ objects, and ABI-compatible signatures.
- Floating-point fields block `Hash`, `Eq`, and `Ord` derives; accidentally deriving them would make the expectation uncompilable.
- Blocklisted types must not leak trait requirements that cannot be satisfied by the hidden or denied type.

## Test/Build Signals
- Source snapshot has 52 lines; report should be compared against this exact expectation file, not inferred from other tests.
- No `bindgen_test_layout_*` functions appear in this expectation.
- Derive attributes are a primary build signal; removing or adding a trait changes whether this fixture compiles.
