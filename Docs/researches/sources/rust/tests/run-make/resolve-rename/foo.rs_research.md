# Research: sources/rust/tests/run-make/resolve-rename/foo.rs

## Purpose

`sources/rust/tests/run-make/resolve-rename/foo.rs` is a Rust library fixture used by the `resolve-rename` run-make case, a run-make regression test for resolve rename. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- Crate-level attributes: `crate_type = "rlib"`.
- Functions/entry points: `foo`.

## Control Flow

The declared functions are small, deterministic bodies used by dependent crates or the harness. Their calls create symbol references that must survive crate-type, LTO, or linker-mode changes.

## Dependencies

- Local same-test siblings include `bar.rs`, `baz.rs`, `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `resolve-rename`. It sets crate-type metadata, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- The main risk is semantic drift: small-looking changes can remove the exact symbol reference, crate attribute, or dependency edge that the harness is trying to exercise.

## Test/Build Signals

- The emitted artifact type and filename must match the crate attributes or harness-supplied `--crate-type` flags.
