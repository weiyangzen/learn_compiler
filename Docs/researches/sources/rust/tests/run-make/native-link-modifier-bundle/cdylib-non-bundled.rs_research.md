# Research: sources/rust/tests/run-make/native-link-modifier-bundle/cdylib-non-bundled.rs

## Purpose

`sources/rust/tests/run-make/native-link-modifier-bundle/cdylib-non-bundled.rs` is a Rust source fixture used by the `native-link-modifier-bundle` run-make case, a native-library linking modifier test for native link modifier bundle. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- External crate edges: `non_bundled`.

## Control Flow

There is no complex runtime flow; the important behavior is crate resolution at compile/link time through the declared `extern crate` dependencies.

## Dependencies

- Rust crates: `non_bundled`.
- Local same-test siblings include `bundled.rs`, `cdylib-bundled.rs`, `native-staticlib.c`, `non-bundled.rs`, `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `native-link-modifier-bundle`. It imports `non_bundled`, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- The main risk is semantic drift: small-looking changes can remove the exact symbol reference, crate attribute, or dependency edge that the harness is trying to exercise.

## Test/Build Signals

- Successful compilation and expected crate resolution are the main signals.
