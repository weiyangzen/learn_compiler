# Research: sources/rust/tests/run-make/no-builtins-lto/main.rs

## Purpose

`sources/rust/tests/run-make/no-builtins-lto/main.rs` is a Rust executable fixture used by the `no-builtins-lto` run-make case, a negative or edge-case compiler behavior test for no builtins lto. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- External crate edges: `no_builtins`.
- Functions/entry points: `main`.

## Control Flow

Execution starts in `main`; it either performs a minimal no-op body for link/output validation or calls local/extern functions so the harness can prove the expected dependency was selected and linked.

## Dependencies

- Rust crates: `no_builtins`.
- Local same-test siblings include `no_builtins.rs`, `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `no-builtins-lto`. It imports `no_builtins`, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- The main risk is semantic drift: small-looking changes can remove the exact symbol reference, crate attribute, or dependency edge that the harness is trying to exercise.

## Test/Build Signals

- The fixture should compile as an executable when selected by `rmake.rs`; runtime success is meaningful if the harness runs it.
