# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/dynamic_loading_template.rs

## Purpose
Exercises dynamic-loading wrappers for template-instantiated functions with distinct Rust method names and signatures.

## Important APIs/Data Structures
- Structs: `TestLib`.
- Public functions/methods include `foo`, `foo1`.

## Control Flow
- Dynamic loading flows from `TestLib::new` to `from_library`, resolves each symbol once, stores function pointers or symbols, and wrapper methods invoke the stored addresses.
- FFI wrapper methods are thin unsafe calls into generated `extern "C"` declarations, usually passing `self` as the first raw pointer argument.

## Dependencies
- `std::os::raw` C ABI scalar types.
- `libloading` for runtime symbol lookup.
- `extern "C"` ABI declarations.

## Integration Points
- Located under `bindgen-tests/tests/expectations/tests`, so it is consumed as the golden Rust output for the matching bindgen test case `dynamic_loading_template.rs`.
- The `TestLib` type is the integration layer between generated bindings and runtime dynamic library loading.
- Extern declarations form the boundary to symbols produced by the original C/C++ fixture.

## Risks
- Dynamic wrappers rely on exact exported symbol names and required/optional lookup behavior; missing symbols fail at construction or panic when unwrapped depending on the fixture.
- Generated unsafe FFI methods assume valid pointers, initialized C++ objects, and ABI-compatible signatures.
- Floating-point fields block `Hash`, `Eq`, and `Ord` derives; accidentally deriving them would make the expectation uncompilable.

## Test/Build Signals
- Source snapshot has 34 lines; report should be compared against this exact expectation file, not inferred from other tests.
- No `bindgen_test_layout_*` functions appear in this expectation.
- Requires the test crate path where `libloading` is available for generated dynamic-loading wrappers.
- Extern declarations require ABI signature checking during Rust compilation, even if no library is linked in the expectation build.
