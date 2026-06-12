# Research: sources/rust/tests/run-make/no-builtins-linker-plugin-lto/no_builtins.rs

## Purpose

`sources/rust/tests/run-make/no-builtins-linker-plugin-lto/no_builtins.rs` is a Rust source fixture used by the `no-builtins-linker-plugin-lto` run-make case, a negative or edge-case compiler behavior test for no builtins linker plugin lto. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- Crate-level attributes: `no_builtins`.
- Functions/entry points: `foo`.

## Control Flow

The declared functions are small, deterministic bodies used by dependent crates or the harness. Their calls create symbol references that must survive crate-type, LTO, or linker-mode changes.

## Dependencies

- Local same-test siblings include `main.rs`, `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `no-builtins-linker-plugin-lto`. It provides a minimal crate body, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- Panic/runtime/builtin attributes affect codegen and link behavior beyond normal Rust type checking.

## Test/Build Signals

- Successful compilation and expected crate resolution are the main signals.
