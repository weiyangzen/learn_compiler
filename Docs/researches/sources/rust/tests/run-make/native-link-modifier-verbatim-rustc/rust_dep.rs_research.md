# Research: sources/rust/tests/run-make/native-link-modifier-verbatim-rustc/rust_dep.rs

## Purpose

`sources/rust/tests/run-make/native-link-modifier-verbatim-rustc/rust_dep.rs` is a Rust source fixture used by the `native-link-modifier-verbatim-rustc` run-make case, a native-library linking modifier test for native link modifier verbatim rustc. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- Functions/entry points: `upstream_native_f`, `rust_dep`.
- Key macros: `assert!`.

## Control Flow

The file exposes ABI-stable functions or imports foreign functions. Calls cross the Rust/native boundary using raw pointers, function pointers, or exported symbols, with checks embedded in the called side or harness.

## Dependencies

- C ABI symbols must be provided by sibling native fixtures or by the platform linker/runtime.
- Local same-test siblings include `rmake.rs`, `upstream_native_dep.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `native-link-modifier-verbatim-rustc`. It uses the C ABI, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- Unsafe pointer or ABI operations rely on exact representation and calling-convention behavior.
- Exported symbol names and ABI signatures must stay aligned with native fixtures and linker expectations.

## Test/Build Signals

- Native symbol inspection or successful FFI linkage/execution confirms the ABI contract.
