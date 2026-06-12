# Research: sources/rust/tests/run-make/raw-dylib-link-ordinal/lib.rs

## Purpose

`sources/rust/tests/run-make/raw-dylib-link-ordinal/lib.rs` is a Rust source fixture used by the `raw-dylib-link-ordinal` run-make case, a raw-dylib import/linking test for raw dylib link ordinal. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- Functions/entry points: `imported_function`, `print_imported_variable`, `library_function`.
- Data/module items: structs none declared directly; enums none declared directly; statics `mut`; modules none declared directly.
- Native link attributes: `name = "exporter", kind = "raw-dylib"`.

## Control Flow

The file exposes ABI-stable functions or imports foreign functions. Calls cross the Rust/native boundary using raw pointers, function pointers, or exported symbols, with checks embedded in the called side or harness.

## Dependencies

- Native libraries requested through `#[link]`: `name = "exporter", kind = "raw-dylib"`.
- C ABI symbols must be provided by sibling native fixtures or by the platform linker/runtime.
- Local same-test siblings include `driver.rs`, `exporter.c`, `exporter.def`, `output.txt`, `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `raw-dylib-link-ordinal`. It uses the C ABI, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- Unsafe pointer or ABI operations rely on exact representation and calling-convention behavior.
- Exported symbol names and ABI signatures must stay aligned with native fixtures and linker expectations.

## Test/Build Signals

- Native symbol inspection or successful FFI linkage/execution confirms the ABI contract.
