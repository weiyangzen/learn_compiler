# Research: sources/rust-bindgen/bindgen-integration/src/lib.rs

## Purpose
Contains Rust integration tests that include build-script generated bindings and verify runtime/compile-time behavior across C++ constructors, statics, bitfields, destructors, parse callbacks, wrapped static functions, and newtype aliases.

## Important APIs/Data Structures
Includes generated modules `bindings` from `test.rs` and `extern_bindings` from `extern.rs`. Tests use `CStr`, `mem::zeroed`, generated constructors/destructors, bitfield accessors, callback-derived traits, and `MacroInteger`.

## Control Flow
Each `#[test]` exercises a specific generated binding path: static arrays and methods, overloads, bitfield setters/getters, bitfield constructors, RAII destructor wrappers via manual `Drop`, virtual destructor counts, item renaming, macro custom integer kind, aggregate return, custom derives/attributes, static function wrappers, colon macro transformation, and newtype alias constants.

## Dependencies
Depends on `build.rs` output in `OUT_DIR`, the native static libraries produced by the build script, and platform ABI support for the generated C++ bindings.

## Integration Points
This is the test consumer proving that bindgen output from the integration build script is usable Rust code.

## Risks
Tests use unsafe FFI and assume generated layouts/calling conventions match the compiled C++ objects. Manual `Drop` implementations must stay aligned with generated destructor names. Some variadic-wrapper checks are target-gated for aarch64-linux.

## Test/Build Signals
`cargo test -p bindgen-integration` is the primary signal; failures identify either generation, linking, ABI, or runtime binding regressions.
