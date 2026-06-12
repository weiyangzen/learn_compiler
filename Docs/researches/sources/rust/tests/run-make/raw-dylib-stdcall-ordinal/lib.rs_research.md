# Research: sources/rust/tests/run-make/raw-dylib-stdcall-ordinal/lib.rs

## Purpose

`sources/rust/tests/run-make/raw-dylib-stdcall-ordinal/lib.rs` is a Rust source fixture used by the `raw-dylib-stdcall-ordinal` run-make case, a raw-dylib import/linking test for raw dylib stdcall ordinal. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- Functions/entry points: `imported_function_stdcall`, `imported_function_fastcall`, `library_function`.
- Native link attributes: `name = "exporter", kind = "raw-dylib"`, `name = "exporter", kind = "raw-dylib"`.

## Control Flow

The declared functions are small, deterministic bodies used by dependent crates or the harness. Their calls create symbol references that must survive crate-type, LTO, or linker-mode changes.

## Dependencies

- Native libraries requested through `#[link]`: `name = "exporter", kind = "raw-dylib"`, `name = "exporter", kind = "raw-dylib"`.
- Local same-test siblings include `driver.rs`, `expected_output.txt`, `exporter-gnu.def`, `exporter-msvc.def`, `exporter.c`, `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `raw-dylib-stdcall-ordinal`. It provides a minimal crate body, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- Unsafe pointer or ABI operations rely on exact representation and calling-convention behavior.

## Test/Build Signals

- Successful compilation and expected crate resolution are the main signals.
