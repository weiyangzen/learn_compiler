# Research: sources/rust/tests/run-make/raw-dylib-whitespace/main.rs

## Purpose

`sources/rust/tests/run-make/raw-dylib-whitespace/main.rs` is a Rust executable fixture used by the `raw-dylib-whitespace` run-make case, a raw-dylib import/linking test for raw dylib whitespace. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- Functions/entry points: `ProcessPrng`, `main`.
- Key macros: `println!`.

## Control Flow

Execution starts in `main`; it either performs a minimal no-op body for link/output validation or calls local/extern functions so the harness can prove the expected dependency was selected and linked.

## Dependencies

- Local same-test siblings include `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `raw-dylib-whitespace`. It provides a minimal crate body, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- Unsafe pointer or ABI operations rely on exact representation and calling-convention behavior.

## Test/Build Signals

- The fixture should compile as an executable when selected by `rmake.rs`; runtime success is meaningful if the harness runs it.
