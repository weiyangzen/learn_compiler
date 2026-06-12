# Research: sources/rust/tests/run-make/rlib-format-packed-bundled-libs-2/native_dep.rs

## Purpose

`sources/rust/tests/run-make/rlib-format-packed-bundled-libs-2/native_dep.rs` is a Rust source fixture used by the `rlib-format-packed-bundled-libs-2` run-make case, a run-make regression test for rlib format packed bundled libs 2. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- Functions/entry points: `native_f1`.

## Control Flow

The file exposes ABI-stable functions or imports foreign functions. Calls cross the Rust/native boundary using raw pointers, function pointers, or exported symbols, with checks embedded in the called side or harness.

## Dependencies

- Local same-test siblings include `main.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `rlib-format-packed-bundled-libs-2`. It exports stable symbol names, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- Exported symbol names and ABI signatures must stay aligned with native fixtures and linker expectations.

## Test/Build Signals

- Native symbol inspection or successful FFI linkage/execution confirms the ABI contract.
