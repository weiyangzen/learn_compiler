# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/dynamic_loading_variable_with_allowlist.rs

## Purpose
Exercises dynamic-loading wrappers for global variables, returning symbol addresses through `libloading`-backed accessors.

## Important APIs/Data Structures
- Structs: `TestLib`.
- Public functions/methods include `foo`, `bar`.

## Control Flow
- Dynamic loading flows from `TestLib::new` to `from_library`, resolves each symbol once, stores function pointers or symbols, and wrapper methods invoke the stored addresses.

## Dependencies
- `std::os::raw` C ABI scalar types.
- `libloading` for runtime symbol lookup.

## Integration Points
- Located under `bindgen-tests/tests/expectations/tests`, so it is consumed as the golden Rust output for the matching bindgen test case `dynamic_loading_variable_with_allowlist.rs`.
- The `TestLib` type is the integration layer between generated bindings and runtime dynamic library loading.

## Risks
- Dynamic wrappers rely on exact exported symbol names and required/optional lookup behavior; missing symbols fail at construction or panic when unwrapped depending on the fixture.
- Generated unsafe FFI methods assume valid pointers, initialized C++ objects, and ABI-compatible signatures.

## Test/Build Signals
- Source snapshot has 31 lines; report should be compared against this exact expectation file, not inferred from other tests.
- No `bindgen_test_layout_*` functions appear in this expectation.
- Requires the test crate path where `libloading` is available for generated dynamic-loading wrappers.
