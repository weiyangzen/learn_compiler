# Research: sources/rust/tests/run-make/print-native-static-libs/bar.rs

## Purpose

`sources/rust/tests/run-make/print-native-static-libs/bar.rs` is a Rust source fixture used by the `print-native-static-libs` run-make case, a native-library linking modifier test for print native static libs. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- Functions/entry points: `my_bar_add`, `g_free`, `g_free2`, `g_free3`.
- Native link attributes: `name = "glib-2.0"`, `name = "glib-2.0"`, `name = "glib-2.0", kind = "raw-dylib"`.

## Control Flow

The file exposes ABI-stable functions or imports foreign functions. Calls cross the Rust/native boundary using raw pointers, function pointers, or exported symbols, with checks embedded in the called side or harness.

## Dependencies

- Standard library modules are used where the source imports `std` APIs for memory casts, atomics, files, paths, environment, or process assertions.
- Native libraries requested through `#[link]`: `name = "glib-2.0"`, `name = "glib-2.0"`, `name = "glib-2.0", kind = "raw-dylib"`.
- C ABI symbols must be provided by sibling native fixtures or by the platform linker/runtime.
- Local same-test siblings include `foo.rs`, `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `print-native-static-libs`. It exports stable symbol names; uses the C ABI, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- Unsafe pointer or ABI operations rely on exact representation and calling-convention behavior.
- Exported symbol names and ABI signatures must stay aligned with native fixtures and linker expectations.

## Test/Build Signals

- Native symbol inspection or successful FFI linkage/execution confirms the ABI contract.
