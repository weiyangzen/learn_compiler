# Research: sources/rust/tests/run-make/native-lib-load-order/b.rs

## Purpose

`sources/rust/tests/run-make/native-lib-load-order/b.rs` is a Rust executable fixture used by the `native-lib-load-order` run-make case, a native-library linking modifier test for native lib load order. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- External crate edges: `a`.
- Functions/entry points: `b`, `main`.
- Native link attributes: `name = "b", kind = "static"`.

## Control Flow

Execution starts in `main`; it either performs a minimal no-op body for link/output validation or calls local/extern functions so the harness can prove the expected dependency was selected and linked.

## Dependencies

- Rust crates: `a`.
- Native libraries requested through `#[link]`: `name = "b", kind = "static"`.
- C ABI symbols must be provided by sibling native fixtures or by the platform linker/runtime.
- Local same-test siblings include `a.c`, `a.rs`, `b.c`, `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `native-lib-load-order`. It imports `a`; uses the C ABI, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- Unsafe pointer or ABI operations rely on exact representation and calling-convention behavior.
- Exported symbol names and ABI signatures must stay aligned with native fixtures and linker expectations.

## Test/Build Signals

- The fixture should compile as an executable when selected by `rmake.rs`; runtime success is meaningful if the harness runs it.
- Native symbol inspection or successful FFI linkage/execution confirms the ABI contract.
