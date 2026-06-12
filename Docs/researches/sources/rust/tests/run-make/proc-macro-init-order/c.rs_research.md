# Research: sources/rust/tests/run-make/proc-macro-init-order/c.rs

## Purpose

`sources/rust/tests/run-make/proc-macro-init-order/c.rs` is a Rust staticlib fixture used by the `proc-macro-init-order` run-make case, a run-make regression test for proc macro init order. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- Crate-level attributes: `crate_type = "staticlib"`.
- External crate edges: `a`, `b`.

## Control Flow

There is no complex runtime flow; the important behavior is crate resolution at compile/link time through the declared `extern crate` dependencies.

## Dependencies

- Rust crates: `a`, `b`.
- Local same-test siblings include `a.rs`, `b.rs`, `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `proc-macro-init-order`. It imports `a`, `b`; sets crate-type metadata, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- The main risk is semantic drift: small-looking changes can remove the exact symbol reference, crate attribute, or dependency edge that the harness is trying to exercise.

## Test/Build Signals

- The emitted artifact type and filename must match the crate attributes or harness-supplied `--crate-type` flags.
