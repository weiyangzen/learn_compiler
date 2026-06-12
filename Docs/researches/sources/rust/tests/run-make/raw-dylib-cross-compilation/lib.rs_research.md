# Research: sources/rust/tests/run-make/raw-dylib-cross-compilation/lib.rs

## Purpose

`sources/rust/tests/run-make/raw-dylib-cross-compilation/lib.rs` is a Rust library fixture used by the `raw-dylib-cross-compilation` run-make case, a raw-dylib import/linking test for raw dylib cross compilation. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- Crate-level attributes: `feature(no_core, lang_items)`, `no_std`, `no_core`, `crate_type = "lib"`, `no_core`.
- Functions/entry points: `extern_fn`, `extern_fn_caller`.
- Native link attributes: `name = "extern_1", kind = "raw-dylib"`.

## Control Flow

The file exposes ABI-stable functions or imports foreign functions. Calls cross the Rust/native boundary using raw pointers, function pointers, or exported symbols, with checks embedded in the called side or harness.

## Dependencies

- Native libraries requested through `#[link]`: `name = "extern_1", kind = "raw-dylib"`.
- C ABI symbols must be provided by sibling native fixtures or by the platform linker/runtime.
- Local same-test siblings include `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `raw-dylib-cross-compilation`. It uses the C ABI; sets crate-type metadata, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- Unsafe pointer or ABI operations rely on exact representation and calling-convention behavior.
- Exported symbol names and ABI signatures must stay aligned with native fixtures and linker expectations.
- Unstable or low-level codegen features can be target-dependent and sensitive to backend changes.

## Test/Build Signals

- The emitted artifact type and filename must match the crate attributes or harness-supplied `--crate-type` flags.
- Native symbol inspection or successful FFI linkage/execution confirms the ABI contract.
