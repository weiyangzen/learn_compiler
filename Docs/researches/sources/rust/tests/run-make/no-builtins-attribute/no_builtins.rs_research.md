# Research: sources/rust/tests/run-make/no-builtins-attribute/no_builtins.rs

## Purpose

`sources/rust/tests/run-make/no-builtins-attribute/no_builtins.rs` is a Rust library fixture used by the `no-builtins-attribute` run-make case, a negative or edge-case compiler behavior test for no builtins attribute. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- Crate-level attributes: `crate_type = "lib"`, `no_builtins`.
- Functions/entry points: `foo`.

## Control Flow

The file exposes ABI-stable functions or imports foreign functions. Calls cross the Rust/native boundary using raw pointers, function pointers, or exported symbols, with checks embedded in the called side or harness.

## Dependencies

- Local same-test siblings include `filecheck.main.txt`, `main.rs`, `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `no-builtins-attribute`. It exports stable symbol names; sets crate-type metadata, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- Exported symbol names and ABI signatures must stay aligned with native fixtures and linker expectations.
- Panic/runtime/builtin attributes affect codegen and link behavior beyond normal Rust type checking.

## Test/Build Signals

- The emitted artifact type and filename must match the crate attributes or harness-supplied `--crate-type` flags.
- Native symbol inspection or successful FFI linkage/execution confirms the ABI contract.
