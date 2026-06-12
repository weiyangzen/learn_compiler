# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/derive-fn-ptr.rs

## Purpose
Checks derive behavior for function pointer aliases and structs that hold optional `extern "C"` callback slots.

## Important APIs/Data Structures
- Structs: `Foo`, `Bar`.
- Type aliases: `my_fun_t`, `my_fun2_t`.
- Derive coverage includes `Default`, `Copy`, `Clone`, `Debug`, `Hash`, `PartialEq`, `Eq`.

## Control Flow
- FFI wrapper methods are thin unsafe calls into generated `extern "C"` declarations, usually passing `self` as the first raw pointer argument.

## Dependencies
- `std::os::raw` C ABI scalar types.
- `std::mem` layout assertions.
- `std::option::Option` for nullable function pointers.
- `extern "C"` ABI declarations.

## Integration Points
- Located under `bindgen-tests/tests/expectations/tests`, so it is consumed as the golden Rust output for the matching bindgen test case `derive-fn-ptr.rs`.
- Extern declarations form the boundary to symbols produced by the original C/C++ fixture.

## Risks
- Generated unsafe FFI methods assume valid pointers, initialized C++ objects, and ABI-compatible signatures.

## Test/Build Signals
- Source snapshot has 59 lines; report should be compared against this exact expectation file, not inferred from other tests.
- No `bindgen_test_layout_*` functions appear in this expectation.
- Derive attributes are a primary build signal; removing or adding a trait changes whether this fixture compiles.
- Extern declarations require ABI signature checking during Rust compilation, even if no library is linked in the expectation build.
