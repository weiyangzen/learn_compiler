# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/dynamic_loading_with_blocklist.rs

## Purpose
Checks dynamic-loading generation when some functions or classes are blocklisted and should not become loaded symbols.

## Important APIs/Data Structures
- Structs: `X`, `TestLib`.
- Public functions/methods include `X_some_function`, `X_some_other_function`, `X_X`, `some_function`, `some_other_function`, `new`, `foo`, `bar`.
- Derive coverage includes `Debug`, `Default`, `Copy`, `Clone`.

## Control Flow
- Dynamic loading flows from `TestLib::new` to `from_library`, resolves each symbol once, stores function pointers or symbols, and wrapper methods invoke the stored addresses.
- FFI wrapper methods are thin unsafe calls into generated `extern "C"` declarations, usually passing `self` as the first raw pointer argument.

## Dependencies
- `std::os::raw` C ABI scalar types.
- `std::mem` layout assertions.
- `libloading` for runtime symbol lookup.
- `extern "C"` ABI declarations.

## Integration Points
- Located under `bindgen-tests/tests/expectations/tests`, so it is consumed as the golden Rust output for the matching bindgen test case `dynamic_loading_with_blocklist.rs`.
- The `TestLib` type is the integration layer between generated bindings and runtime dynamic library loading.
- Extern declarations form the boundary to symbols produced by the original C/C++ fixture.
- Names containing `__bindgen` are bindgen-generated disambiguation helpers and should not be treated as source API names.

## Risks
- Dynamic wrappers rely on exact exported symbol names and required/optional lookup behavior; missing symbols fail at construction or panic when unwrapped depending on the fixture.
- Generated unsafe FFI methods assume valid pointers, initialized C++ objects, and ABI-compatible signatures.
- Blocklisted types must not leak trait requirements that cannot be satisfied by the hidden or denied type.

## Test/Build Signals
- Source snapshot has 76 lines; report should be compared against this exact expectation file, not inferred from other tests.
- No `bindgen_test_layout_*` functions appear in this expectation.
- Derive attributes are a primary build signal; removing or adding a trait changes whether this fixture compiles.
- Requires the test crate path where `libloading` is available for generated dynamic-loading wrappers.
- Extern declarations require ABI signature checking during Rust compilation, even if no library is linked in the expectation build.
