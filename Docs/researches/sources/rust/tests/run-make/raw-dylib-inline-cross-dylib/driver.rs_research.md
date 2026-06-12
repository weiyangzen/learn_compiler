# Research: sources/rust/tests/run-make/raw-dylib-inline-cross-dylib/driver.rs

## Purpose

`sources/rust/tests/run-make/raw-dylib-inline-cross-dylib/driver.rs` is a Rust executable fixture used by the `raw-dylib-inline-cross-dylib` run-make case, a raw-dylib import/linking test for raw dylib inline cross dylib. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- External crate edges: `raw_dylib_test`, `raw_dylib_test_wrapper`.
- Functions/entry points: `extern_fn_2`, `main`.
- Native link attributes: `name = "extern_2", kind = "raw-dylib"`.

## Control Flow

Execution starts in `main`; it either performs a minimal no-op body for link/output validation or calls local/extern functions so the harness can prove the expected dependency was selected and linked.

## Dependencies

- Rust crates: `raw_dylib_test`, `raw_dylib_test_wrapper`.
- Native libraries requested through `#[link]`: `name = "extern_2", kind = "raw-dylib"`.
- C ABI symbols must be provided by sibling native fixtures or by the platform linker/runtime.
- Local same-test siblings include `extern_1.c`, `extern_2.c`, `lib.rs`, `lib_wrapper.rs`, `output.txt`, `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `raw-dylib-inline-cross-dylib`. It imports `raw_dylib_test`, `raw_dylib_test_wrapper`; uses the C ABI, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- Unsafe pointer or ABI operations rely on exact representation and calling-convention behavior.
- Exported symbol names and ABI signatures must stay aligned with native fixtures and linker expectations.

## Test/Build Signals

- The fixture should compile as an executable when selected by `rmake.rs`; runtime success is meaningful if the harness runs it.
- Native symbol inspection or successful FFI linkage/execution confirms the ABI contract.
