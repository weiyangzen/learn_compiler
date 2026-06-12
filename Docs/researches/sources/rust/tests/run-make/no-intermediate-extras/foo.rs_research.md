# Research: sources/rust/tests/run-make/no-intermediate-extras/foo.rs

## Purpose

`sources/rust/tests/run-make/no-intermediate-extras/foo.rs` is a Rust source fixture used by the `no-intermediate-extras` run-make case, a negative or edge-case compiler behavior test for no intermediate extras. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- The file intentionally declares no Rust symbols; its empty or minimal crate body is itself the fixture for crate discovery/output behavior.

## Control Flow

The source has no meaningful runtime flow; its compile-time attributes, crate name, or empty body are the behavior under test.

## Dependencies

- Local same-test siblings include `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `no-intermediate-extras`. It provides a minimal crate body, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- The main risk is semantic drift: small-looking changes can remove the exact symbol reference, crate attribute, or dependency edge that the harness is trying to exercise.

## Test/Build Signals

- Successful compilation and expected crate resolution are the main signals.
