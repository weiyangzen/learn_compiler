# Research: sources/rust/tests/run-make/native-link-modifier-bundle/non-bundled.rs

## Purpose

`sources/rust/tests/run-make/native-link-modifier-bundle/non-bundled.rs` is a Rust source fixture used by the `native-link-modifier-bundle` run-make case, a native-library linking modifier test for native link modifier bundle. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- Functions/entry points: `native_func`, `wrapped_func`.
- Native link attributes: `name = "native-staticlib", kind = "static", modifiers = "-bundle"`.

## Control Flow

The file exposes ABI-stable functions or imports foreign functions. Calls cross the Rust/native boundary using raw pointers, function pointers, or exported symbols, with checks embedded in the called side or harness.

## Dependencies

- Native libraries requested through `#[link]`: `name = "native-staticlib", kind = "static", modifiers = "-bundle"`.
- C ABI symbols must be provided by sibling native fixtures or by the platform linker/runtime.
- Local same-test siblings include `bundled.rs`, `cdylib-bundled.rs`, `cdylib-non-bundled.rs`, `native-staticlib.c`, `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `native-link-modifier-bundle`. It exports stable symbol names; uses the C ABI, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- Unsafe pointer or ABI operations rely on exact representation and calling-convention behavior.
- Exported symbol names and ABI signatures must stay aligned with native fixtures and linker expectations.

## Test/Build Signals

- Native symbol inspection or successful FFI linkage/execution confirms the ABI contract.
