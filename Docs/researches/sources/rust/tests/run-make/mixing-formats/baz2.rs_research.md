# Research: sources/rust/tests/run-make/mixing-formats/baz2.rs

## Purpose

`sources/rust/tests/run-make/mixing-formats/baz2.rs` is a Rust executable fixture used by the `mixing-formats` run-make case, a linkage-format compatibility test for mixing formats. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- External crate edges: `bar1`, `bar2`.
- Functions/entry points: `main`.

## Control Flow

Execution starts in `main`; it either performs a minimal no-op body for link/output validation or calls local/extern functions so the harness can prove the expected dependency was selected and linked.

## Dependencies

- Rust crates: `bar1`, `bar2`.
- Local same-test siblings include `bar1.rs`, `bar2.rs`, `baz.rs`, `foo.rs`, `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `mixing-formats`. It imports `bar1`, `bar2`, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- The main risk is semantic drift: small-looking changes can remove the exact symbol reference, crate attribute, or dependency edge that the harness is trying to exercise.

## Test/Build Signals

- The fixture should compile as an executable when selected by `rmake.rs`; runtime success is meaningful if the harness runs it.
