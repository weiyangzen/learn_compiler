# Research: sources/rust/tests/run-make/reproducible-build-2/reproducible-build-aux.rs

## Purpose

`sources/rust/tests/run-make/reproducible-build-2/reproducible-build-aux.rs` is a Rust library fixture used by the `reproducible-build-2` run-make case, a reproducible-build metadata and linker-output test. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- Crate-level attributes: `crate_type = "lib"`.
- Functions/entry points: `regular_fn`, `generic_fn`, `drop`, `foo`.
- Data/module items: structs `Struct`, `TupleStruct`; enums `Enum`; statics `STATIC`; modules none declared directly.

## Control Flow

The declared functions are small, deterministic bodies used by dependent crates or the harness. Their calls create symbol references that must survive crate-type, LTO, or linker-mode changes.

## Dependencies

- Standard library modules are used where the source imports `std` APIs for memory casts, atomics, files, paths, environment, or process assertions.
- Local same-test siblings include `linker.rs`, `reproducible-build.rs`, `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `reproducible-build-2`. It sets crate-type metadata, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- The main risk is semantic drift: small-looking changes can remove the exact symbol reference, crate attribute, or dependency edge that the harness is trying to exercise.

## Test/Build Signals

- The emitted artifact type and filename must match the crate attributes or harness-supplied `--crate-type` flags.
