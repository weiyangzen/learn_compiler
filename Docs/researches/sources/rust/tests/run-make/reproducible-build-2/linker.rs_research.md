# Research: sources/rust/tests/run-make/reproducible-build-2/linker.rs

## Purpose

`sources/rust/tests/run-make/reproducible-build-2/linker.rs` is a Rust executable fixture used by the `reproducible-build-2` run-make case, a reproducible-build metadata and linker-output test. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- Functions/entry points: `main`, `hash`.
- Key macros: `assert!`.

## Control Flow

Execution starts in `main`; it either performs a minimal no-op body for link/output validation or calls local/extern functions so the harness can prove the expected dependency was selected and linked.

## Dependencies

- Standard library modules are used where the source imports `std` APIs for memory casts, atomics, files, paths, environment, or process assertions.
- Local same-test siblings include `reproducible-build-aux.rs`, `reproducible-build.rs`, `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `reproducible-build-2`. It provides a minimal crate body, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- The main risk is semantic drift: small-looking changes can remove the exact symbol reference, crate attribute, or dependency edge that the harness is trying to exercise.

## Test/Build Signals

- The fixture should compile as an executable when selected by `rmake.rs`; runtime success is meaningful if the harness runs it.
