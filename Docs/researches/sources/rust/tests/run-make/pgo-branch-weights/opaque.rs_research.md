# Research: sources/rust/tests/run-make/pgo-branch-weights/opaque.rs

## Purpose

`sources/rust/tests/run-make/pgo-branch-weights/opaque.rs` is a Rust library fixture used by the `pgo-branch-weights` run-make case, a profile/optimization artifact test for pgo branch weights. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- Crate-level attributes: `crate_name = "opaque"`, `crate_type = "rlib"`.
- Functions/entry points: `f1`, `f2`, `f3`.

## Control Flow

The declared functions are small, deterministic bodies used by dependent crates or the harness. Their calls create symbol references that must survive crate-type, LTO, or linker-mode changes.

## Dependencies

- Local same-test siblings include `filecheck-patterns.txt`, `interesting.rs`, `main.rs`, `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `pgo-branch-weights`. It sets crate-type metadata, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- The main risk is semantic drift: small-looking changes can remove the exact symbol reference, crate attribute, or dependency edge that the harness is trying to exercise.

## Test/Build Signals

- The emitted artifact type and filename must match the crate attributes or harness-supplied `--crate-type` flags.
