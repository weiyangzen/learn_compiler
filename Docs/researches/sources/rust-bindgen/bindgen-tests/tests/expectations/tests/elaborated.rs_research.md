# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/elaborated.rs

## Purpose
Verifies elaborated C/C++ type references are reduced to a usable Rust type alias and referenced by generated extern functions.

## Important APIs/Data Structures
- Type aliases: `whatever_whatever_t`.
- Public functions/methods include `something`.

## Control Flow
- FFI wrapper methods are thin unsafe calls into generated `extern "C"` declarations, usually passing `self` as the first raw pointer argument.

## Dependencies
- `std::os::raw` C ABI scalar types.
- `extern "C"` ABI declarations.

## Integration Points
- Located under `bindgen-tests/tests/expectations/tests`, so it is consumed as the golden Rust output for the matching bindgen test case `elaborated.rs`.
- Extern declarations form the boundary to symbols produced by the original C/C++ fixture.

## Risks
- Generated unsafe FFI methods assume valid pointers, initialized C++ objects, and ABI-compatible signatures.

## Test/Build Signals
- Source snapshot has 6 lines; report should be compared against this exact expectation file, not inferred from other tests.
- No `bindgen_test_layout_*` functions appear in this expectation.
- Extern declarations require ABI signature checking during Rust compilation, even if no library is linked in the expectation build.
