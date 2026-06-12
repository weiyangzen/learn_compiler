# Research: sources/rust/tests/run-make/no-builtins-lto/no_builtins.rs

## Purpose

`sources/rust/tests/run-make/no-builtins-lto/no_builtins.rs` is a Rust library fixture used by the `no-builtins-lto` run-make case, a negative or edge-case compiler behavior test for no builtins lto. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- Crate-level attributes: `crate_type = "lib"`, `no_builtins`.

## Control Flow

The source has no meaningful runtime flow; its compile-time attributes, crate name, or empty body are the behavior under test.

## Dependencies

- Local same-test siblings include `main.rs`, `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `no-builtins-lto`. It sets crate-type metadata, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- Panic/runtime/builtin attributes affect codegen and link behavior beyond normal Rust type checking.

## Test/Build Signals

- The emitted artifact type and filename must match the crate attributes or harness-supplied `--crate-type` flags.
