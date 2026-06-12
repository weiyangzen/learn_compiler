# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/disable-nested-struct-naming.rs

## Purpose
Checks naming of nested and anonymous structs when nested-struct naming is disabled, including generated top-level anonymous names.

## Important APIs/Data Structures
- Structs: `foo`, `bar1`, `bar1__bindgen_ty_1`, `bar1__bindgen_ty_1__bindgen_ty_1`, `bar4`, `_bindgen_ty_1`, `_bindgen_ty_1__bindgen_ty_1`, `baz`.
- Static variables: `anon1`.
- Derive coverage includes `Debug`, `Default`, `Copy`, `Clone`.

## Control Flow
- FFI wrapper methods are thin unsafe calls into generated `extern "C"` declarations, usually passing `self` as the first raw pointer argument.

## Dependencies
- `std::os::raw` C ABI scalar types.
- `std::mem` layout assertions.
- `extern "C"` ABI declarations.

## Integration Points
- Located under `bindgen-tests/tests/expectations/tests`, so it is consumed as the golden Rust output for the matching bindgen test case `disable-nested-struct-naming.rs`.
- Extern declarations form the boundary to symbols produced by the original C/C++ fixture.
- Names containing `__bindgen` are bindgen-generated disambiguation helpers and should not be treated as source API names.

## Risks
- Generated unsafe FFI methods assume valid pointers, initialized C++ objects, and ABI-compatible signatures.

## Test/Build Signals
- Source snapshot has 122 lines; report should be compared against this exact expectation file, not inferred from other tests.
- No `bindgen_test_layout_*` functions appear in this expectation.
- Derive attributes are a primary build signal; removing or adding a trait changes whether this fixture compiles.
- Extern declarations require ABI signature checking during Rust compilation, even if no library is linked in the expectation build.
