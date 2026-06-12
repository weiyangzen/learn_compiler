# Research: sources/rust/tests/run-make/no-cdylib-as-rdylib/bar.rs

## Purpose

`sources/rust/tests/run-make/no-cdylib-as-rdylib/bar.rs` is a Rust source fixture used by the `no-cdylib-as-rdylib` run-make case, a negative or edge-case compiler behavior test for no cdylib as rdylib. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- Functions/entry points: `bar`.

## Control Flow

The declared functions are small, deterministic bodies used by dependent crates or the harness. Their calls create symbol references that must survive crate-type, LTO, or linker-mode changes.

## Dependencies

- Local same-test siblings include `foo.rs`, `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `no-cdylib-as-rdylib`. It provides a minimal crate body, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- The main risk is semantic drift: small-looking changes can remove the exact symbol reference, crate attribute, or dependency edge that the harness is trying to exercise.

## Test/Build Signals

- Successful compilation and expected crate resolution are the main signals.
