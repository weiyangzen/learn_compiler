# Research: sources/rust/tests/run-make/mixing-deps/both.rs

## Purpose

`sources/rust/tests/run-make/mixing-deps/both.rs` is a Rust dylib fixture used by the `mixing-deps` run-make case, a linkage-format compatibility test for mixing deps. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- Crate-level attributes: `crate_type = "rlib"`, `crate_type = "dylib"`.
- Data/module items: structs none declared directly; enums none declared directly; statics `foo`; modules none declared directly.

## Control Flow

The source has no meaningful runtime flow; its compile-time attributes, crate name, or empty body are the behavior under test.

## Dependencies

- Local same-test siblings include `dylib.rs`, `prog.rs`, `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `mixing-deps`. It sets crate-type metadata, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- The main risk is semantic drift: small-looking changes can remove the exact symbol reference, crate attribute, or dependency edge that the harness is trying to exercise.

## Test/Build Signals

- The emitted artifact type and filename must match the crate attributes or harness-supplied `--crate-type` flags.
