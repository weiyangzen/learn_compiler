# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/duplicated-definition-count.rs

## Purpose
Ensures duplicate C++ member function names are counted and renamed consistently in extern bindings and Rust wrapper methods.

## Important APIs/Data Structures
- Structs: `BitStream`.
- Public functions/methods include `BitStream_Write`, `BitStream_Write1`, `BitStream_Write11`, `Write`, `Write1`, `Write11`.
- Derive coverage includes `Debug`, `Default`, `Copy`, `Clone`.

## Control Flow
- FFI wrapper methods are thin unsafe calls into generated `extern "C"` declarations, usually passing `self` as the first raw pointer argument.

## Dependencies
- `std::os::raw` C ABI scalar types.
- `std::mem` layout assertions.
- `extern "C"` ABI declarations.

## Integration Points
- Located under `bindgen-tests/tests/expectations/tests`, so it is consumed as the golden Rust output for the matching bindgen test case `duplicated-definition-count.rs`.
- Extern declarations form the boundary to symbols produced by the original C/C++ fixture.

## Risks
- Generated unsafe FFI methods assume valid pointers, initialized C++ objects, and ABI-compatible signatures.

## Test/Build Signals
- Source snapshot has 53 lines; report should be compared against this exact expectation file, not inferred from other tests.
- No `bindgen_test_layout_*` functions appear in this expectation.
- Derive attributes are a primary build signal; removing or adding a trait changes whether this fixture compiles.
- Extern declarations require ABI signature checking during Rust compilation, even if no library is linked in the expectation build.
