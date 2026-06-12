# Research: sources/rust/tests/run-make/native-link-modifier-verbatim-linker/main.rs

## Purpose

`sources/rust/tests/run-make/native-link-modifier-verbatim-linker/main.rs` is a Rust executable fixture used by the `native-link-modifier-verbatim-linker` run-make case, a native-library linking modifier test for native link modifier verbatim linker. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- Functions/entry points: `local_native_f`, `main`.
- Key macros: `assert!`.

## Control Flow

Execution starts in `main`; it either performs a minimal no-op body for link/output validation or calls local/extern functions so the harness can prove the expected dependency was selected and linked.

## Dependencies

- C ABI symbols must be provided by sibling native fixtures or by the platform linker/runtime.
- Local same-test siblings include `local_native_dep.rs`, `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `native-link-modifier-verbatim-linker`. It uses the C ABI, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- Unsafe pointer or ABI operations rely on exact representation and calling-convention behavior.
- Exported symbol names and ABI signatures must stay aligned with native fixtures and linker expectations.

## Test/Build Signals

- The fixture should compile as an executable when selected by `rmake.rs`; runtime success is meaningful if the harness runs it.
- Native symbol inspection or successful FFI linkage/execution confirms the ABI contract.
