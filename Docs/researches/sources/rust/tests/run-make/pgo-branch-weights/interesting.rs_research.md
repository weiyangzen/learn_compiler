# Research: sources/rust/tests/run-make/pgo-branch-weights/interesting.rs

## Purpose

`sources/rust/tests/run-make/pgo-branch-weights/interesting.rs` is a Rust library fixture used by the `pgo-branch-weights` run-make case, a profile/optimization artifact test for pgo branch weights. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- Crate-level attributes: `crate_name = "interesting"`, `crate_type = "rlib"`.
- External crate edges: `opaque`.
- Functions/entry points: `function_called_twice`, `function_called_42_times`, `function_called_never`.

## Control Flow

The file exposes ABI-stable functions or imports foreign functions. Calls cross the Rust/native boundary using raw pointers, function pointers, or exported symbols, with checks embedded in the called side or harness.

## Dependencies

- Rust crates: `opaque`.
- Local same-test siblings include `filecheck-patterns.txt`, `main.rs`, `opaque.rs`, `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `pgo-branch-weights`. It imports `opaque`; exports stable symbol names; sets crate-type metadata, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- Exported symbol names and ABI signatures must stay aligned with native fixtures and linker expectations.

## Test/Build Signals

- The emitted artifact type and filename must match the crate attributes or harness-supplied `--crate-type` flags.
- Native symbol inspection or successful FFI linkage/execution confirms the ABI contract.
