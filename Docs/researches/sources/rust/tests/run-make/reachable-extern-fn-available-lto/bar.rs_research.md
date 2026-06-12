# Research: sources/rust/tests/run-make/reachable-extern-fn-available-lto/bar.rs

## Purpose

`sources/rust/tests/run-make/reachable-extern-fn-available-lto/bar.rs` is a Rust source fixture used by the `reachable-extern-fn-available-lto` run-make case, a run-make regression test for reachable extern fn available lto. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- External crate edges: `foo`.

## Control Flow

There is no complex runtime flow; the important behavior is crate resolution at compile/link time through the declared `extern crate` dependencies.

## Dependencies

- Rust crates: `foo`.
- Local same-test siblings include `foo.c`, `foo.rs`, `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `reachable-extern-fn-available-lto`. It imports `foo`, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- The main risk is semantic drift: small-looking changes can remove the exact symbol reference, crate attribute, or dependency edge that the harness is trying to exercise.

## Test/Build Signals

- Successful compilation and expected crate resolution are the main signals.
