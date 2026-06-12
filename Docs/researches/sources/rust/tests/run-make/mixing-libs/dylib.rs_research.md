# Research: sources/rust/tests/run-make/mixing-libs/dylib.rs

## Purpose

`sources/rust/tests/run-make/mixing-libs/dylib.rs` is a Rust dylib fixture used by the `mixing-libs` run-make case, a linkage-format compatibility test for mixing libs. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- Crate-level attributes: `crate_type = "dylib"`.
- External crate edges: `rlib`.
- Functions/entry points: `dylib`.

## Control Flow

There is no complex runtime flow; the important behavior is crate resolution at compile/link time through the declared `extern crate` dependencies.

## Dependencies

- Rust crates: `rlib`.
- Local same-test siblings include `prog.rs`, `rlib.rs`, `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `mixing-libs`. It imports `rlib`; sets crate-type metadata, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- The main risk is semantic drift: small-looking changes can remove the exact symbol reference, crate attribute, or dependency edge that the harness is trying to exercise.

## Test/Build Signals

- The emitted artifact type and filename must match the crate attributes or harness-supplied `--crate-type` flags.
