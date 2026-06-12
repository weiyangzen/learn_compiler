# Research: sources/rust/tests/run-make/print-check-cfg/lib.rs

## Purpose

`sources/rust/tests/run-make/print-check-cfg/lib.rs` is a Rust source fixture used by the `print-check-cfg` run-make case, a run-make regression test for print check cfg. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- The file intentionally declares no Rust symbols; its empty or minimal crate body is itself the fixture for crate discovery/output behavior.

## Control Flow

The source has no meaningful runtime flow; its compile-time attributes, crate name, or empty body are the behavior under test.

## Dependencies

- Local same-test siblings include `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `print-check-cfg`. It provides a minimal crate body, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- The main risk is semantic drift: small-looking changes can remove the exact symbol reference, crate attribute, or dependency edge that the harness is trying to exercise.

## Test/Build Signals

- Successful compilation and expected crate resolution are the main signals.
