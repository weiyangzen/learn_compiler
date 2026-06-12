# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/deleted-function.rs

## Purpose
Checks that deleted C++ functions are omitted from the generated Rust surface while non-deleted inline, out-of-line, and constructor bindings remain callable.

## Important APIs/Data Structures
- Structs: `A`, `B`, `C`.
- Public functions/methods include `A_inline_definition`, `A_out_of_line_definition`, `inline_definition`, `out_of_line_definition`, `C_C`, `new`.
- Derive coverage includes `Debug`, `Default`, `Copy`, `Clone`.

## Control Flow
- FFI wrapper methods are thin unsafe calls into generated `extern "C"` declarations, usually passing `self` as the first raw pointer argument.

## Dependencies
- `std::mem` layout assertions.
- `extern "C"` ABI declarations.

## Integration Points
- Located under `bindgen-tests/tests/expectations/tests`, so it is consumed as the golden Rust output for the matching bindgen test case `deleted-function.rs`.
- Extern declarations form the boundary to symbols produced by the original C/C++ fixture.
- Names containing `__bindgen` are bindgen-generated disambiguation helpers and should not be treated as source API names.

## Risks
- Generated unsafe FFI methods assume valid pointers, initialized C++ objects, and ABI-compatible signatures.

## Test/Build Signals
- Source snapshot has 61 lines; report should be compared against this exact expectation file, not inferred from other tests.
- No `bindgen_test_layout_*` functions appear in this expectation.
- Derive attributes are a primary build signal; removing or adding a trait changes whether this fixture compiles.
- Extern declarations require ABI signature checking during Rust compilation, even if no library is linked in the expectation build.
