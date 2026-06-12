# Research: sources/rust/tests/run-make/native-lib-load-order/a.rs

## Purpose

`sources/rust/tests/run-make/native-lib-load-order/a.rs` is a Rust library fixture used by the `native-lib-load-order` run-make case, a native-library linking modifier test for native lib load order. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- Crate-level attributes: `crate_type = "rlib"`.
- Functions/entry points: `a`.
- Native link attributes: `name = "a", kind = "static"`.

## Control Flow

The file exposes ABI-stable functions or imports foreign functions. Calls cross the Rust/native boundary using raw pointers, function pointers, or exported symbols, with checks embedded in the called side or harness.

## Dependencies

- Native libraries requested through `#[link]`: `name = "a", kind = "static"`.
- C ABI symbols must be provided by sibling native fixtures or by the platform linker/runtime.
- Local same-test siblings include `a.c`, `b.c`, `b.rs`, `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `native-lib-load-order`. It uses the C ABI; sets crate-type metadata, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- Exported symbol names and ABI signatures must stay aligned with native fixtures and linker expectations.

## Test/Build Signals

- The emitted artifact type and filename must match the crate attributes or harness-supplied `--crate-type` flags.
- Native symbol inspection or successful FFI linkage/execution confirms the ABI contract.
