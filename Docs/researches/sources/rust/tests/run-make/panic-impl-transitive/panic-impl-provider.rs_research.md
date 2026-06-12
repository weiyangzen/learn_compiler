# Research: sources/rust/tests/run-make/panic-impl-transitive/panic-impl-provider.rs

## Purpose

`sources/rust/tests/run-make/panic-impl-transitive/panic-impl-provider.rs` is a Rust library fixture used by the `panic-impl-transitive` run-make case, a run-make regression test for panic impl transitive. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- Crate-level attributes: `crate_type = "rlib"`, `no_std`.
- Functions/entry points: `panic`.

## Control Flow

The declared functions are small, deterministic bodies used by dependent crates or the harness. Their calls create symbol references that must survive crate-type, LTO, or linker-mode changes.

## Dependencies

- Local same-test siblings include `panic-impl-consumer.rs`, `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `panic-impl-transitive`. It sets crate-type metadata, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- Panic/runtime/builtin attributes affect codegen and link behavior beyond normal Rust type checking.

## Test/Build Signals

- The emitted artifact type and filename must match the crate attributes or harness-supplied `--crate-type` flags.
