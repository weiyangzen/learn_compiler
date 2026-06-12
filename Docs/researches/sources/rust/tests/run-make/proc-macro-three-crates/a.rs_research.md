# Research: sources/rust/tests/run-make/proc-macro-three-crates/a.rs

## Purpose

`sources/rust/tests/run-make/proc-macro-three-crates/a.rs` is a Rust source fixture used by the `proc-macro-three-crates` run-make case, a run-make regression test for proc macro three crates. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- Crate-level attributes: `allow(unused)`, `crate_type = "proc-macro"`.

## Control Flow

The source has no meaningful runtime flow; its compile-time attributes, crate name, or empty body are the behavior under test.

## Dependencies

- Local same-test siblings include `b.rs`, `c.rs`, `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `proc-macro-three-crates`. It sets crate-type metadata, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- The main risk is semantic drift: small-looking changes can remove the exact symbol reference, crate attribute, or dependency edge that the harness is trying to exercise.

## Test/Build Signals

- The emitted artifact type and filename must match the crate attributes or harness-supplied `--crate-type` flags.
