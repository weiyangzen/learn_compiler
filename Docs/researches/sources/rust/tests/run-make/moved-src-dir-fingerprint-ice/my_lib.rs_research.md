# Research: sources/rust/tests/run-make/moved-src-dir-fingerprint-ice/my_lib.rs

## Purpose

`sources/rust/tests/run-make/moved-src-dir-fingerprint-ice/my_lib.rs` is a Rust source fixture used by the `moved-src-dir-fingerprint-ice` run-make case, a run-make regression test for moved src dir fingerprint ice. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- Functions/entry points: `my_fn`.

## Control Flow

The declared functions are small, deterministic bodies used by dependent crates or the harness. Their calls create symbol references that must survive crate-type, LTO, or linker-mode changes.

## Dependencies

- Local same-test siblings include `main.rs`, `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `moved-src-dir-fingerprint-ice`. It provides a minimal crate body, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- The main risk is semantic drift: small-looking changes can remove the exact symbol reference, crate attribute, or dependency edge that the harness is trying to exercise.

## Test/Build Signals

- Successful compilation and expected crate resolution are the main signals.
