# Research: sources/rust/tests/run-make/moved-src-dir-fingerprint-ice/main.rs

## Purpose

`sources/rust/tests/run-make/moved-src-dir-fingerprint-ice/main.rs` is a Rust executable fixture used by the `moved-src-dir-fingerprint-ice` run-make case, a run-make regression test for moved src dir fingerprint ice. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- External crate edges: `my_lib`.
- Functions/entry points: `main`.

## Control Flow

Execution starts in `main`; it either performs a minimal no-op body for link/output validation or calls local/extern functions so the harness can prove the expected dependency was selected and linked.

## Dependencies

- Rust crates: `my_lib`.
- Local same-test siblings include `my_lib.rs`, `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `moved-src-dir-fingerprint-ice`. It imports `my_lib`, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- The main risk is semantic drift: small-looking changes can remove the exact symbol reference, crate attribute, or dependency edge that the harness is trying to exercise.

## Test/Build Signals

- The fixture should compile as an executable when selected by `rmake.rs`; runtime success is meaningful if the harness runs it.
