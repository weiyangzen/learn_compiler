# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/derive-debug-function-pointer.rs

## Purpose
Verifies `Debug`, `Copy`, and `Clone` derivation for a struct containing an optional function pointer type alias.

## Important APIs/Data Structures
- Structs: `Nice`.
- Type aliases: `Nice_Function`.
- Derive coverage includes `Debug`, `Copy`, `Clone`.

## Control Flow
- FFI wrapper methods are thin unsafe calls into generated `extern "C"` declarations, usually passing `self` as the first raw pointer argument.
- Default construction is explicit where derive is unavailable, using zeroed arrays, null pointers, or defaulted helper fields as appropriate.

## Dependencies
- `std::os::raw` C ABI scalar types.
- `std::mem` layout assertions.
- `std::ptr` raw pointer helpers.
- `std::option::Option` for nullable function pointers.
- `extern "C"` ABI declarations.

## Integration Points
- Located under `bindgen-tests/tests/expectations/tests`, so it is consumed as the golden Rust output for the matching bindgen test case `derive-debug-function-pointer.rs`.
- Extern declarations form the boundary to symbols produced by the original C/C++ fixture.

## Risks
- Generated unsafe FFI methods assume valid pointers, initialized C++ objects, and ABI-compatible signatures.

## Test/Build Signals
- Source snapshot has 28 lines; report should be compared against this exact expectation file, not inferred from other tests.
- No `bindgen_test_layout_*` functions appear in this expectation.
- Derive attributes are a primary build signal; removing or adding a trait changes whether this fixture compiles.
- Extern declarations require ABI signature checking during Rust compilation, even if no library is linked in the expectation build.
