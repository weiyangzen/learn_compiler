# Research: sources/rust/tests/run-make/remap-path-prefix-consts/runner.rs

## Purpose

`sources/rust/tests/run-make/remap-path-prefix-consts/runner.rs` is a Rust executable fixture used by the `remap-path-prefix-consts` run-make case, a path-remapping regression test for remap path prefix consts. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- External crate edges: `location_caller`.
- Functions/entry points: `main`.
- Key macros: `println!`, `assert_eq!`.

## Control Flow

Execution starts in `main`; it either performs a minimal no-op body for link/output validation or calls local/extern functions so the harness can prove the expected dependency was selected and linked.

## Dependencies

- Rust crates: `location_caller`.
- Local same-test siblings include `location-caller.rs`, `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `remap-path-prefix-consts`. It imports `location_caller`, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- The main risk is semantic drift: small-looking changes can remove the exact symbol reference, crate attribute, or dependency edge that the harness is trying to exercise.

## Test/Build Signals

- The fixture should compile as an executable when selected by `rmake.rs`; runtime success is meaningful if the harness runs it.
