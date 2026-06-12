# Research: sources/rust/tests/run-make/no-builtins-attribute/main.rs

## Purpose

`sources/rust/tests/run-make/no-builtins-attribute/main.rs` is a Rust executable fixture used by the `no-builtins-attribute` run-make case, a negative or edge-case compiler behavior test for no builtins attribute. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- External crate edges: `no_builtins`.
- Functions/entry points: `call_foo`, `main`.

## Control Flow

Execution starts in `main`; it either performs a minimal no-op body for link/output validation or calls local/extern functions so the harness can prove the expected dependency was selected and linked.

## Dependencies

- Rust crates: `no_builtins`.
- Local same-test siblings include `filecheck.main.txt`, `no_builtins.rs`, `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `no-builtins-attribute`. It imports `no_builtins`; exports stable symbol names, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- Exported symbol names and ABI signatures must stay aligned with native fixtures and linker expectations.

## Test/Build Signals

- The fixture should compile as an executable when selected by `rmake.rs`; runtime success is meaningful if the harness runs it.
- Native symbol inspection or successful FFI linkage/execution confirms the ABI contract.
