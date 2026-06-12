# Research: sources/rust/tests/run-make/raw-dylib-c/driver.rs

## Purpose

`sources/rust/tests/run-make/raw-dylib-c/driver.rs` is a Rust executable fixture used by the `raw-dylib-c` run-make case, a raw-dylib import/linking test for raw dylib c. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- External crate edges: `raw_dylib_test`.
- Functions/entry points: `main`.

## Control Flow

Execution starts in `main`; it either performs a minimal no-op body for link/output validation or calls local/extern functions so the harness can prove the expected dependency was selected and linked.

## Dependencies

- Rust crates: `raw_dylib_test`.
- Local same-test siblings include `extern_1.c`, `extern_2.c`, `lib.rs`, `output.txt`, `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `raw-dylib-c`. It imports `raw_dylib_test`, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- The main risk is semantic drift: small-looking changes can remove the exact symbol reference, crate attribute, or dependency edge that the harness is trying to exercise.

## Test/Build Signals

- The fixture should compile as an executable when selected by `rmake.rs`; runtime success is meaningful if the harness runs it.
