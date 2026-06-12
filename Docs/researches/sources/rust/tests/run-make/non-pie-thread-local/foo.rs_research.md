# Research: sources/rust/tests/run-make/non-pie-thread-local/foo.rs

## Purpose

`sources/rust/tests/run-make/non-pie-thread-local/foo.rs` is a Rust staticlib fixture used by the `non-pie-thread-local` run-make case, a run-make regression test for non pie thread local. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- Crate-level attributes: `crate_type = "staticlib"`.
- Functions/entry points: `drop`, `foo`.
- Data/module items: structs `Destroy`; enums none declared directly; statics `X`; modules none declared directly.
- Key macros: `thread_local!`, `println!`.

## Control Flow

The file exposes ABI-stable functions or imports foreign functions. Calls cross the Rust/native boundary using raw pointers, function pointers, or exported symbols, with checks embedded in the called side or harness.

## Dependencies

- C ABI symbols must be provided by sibling native fixtures or by the platform linker/runtime.
- Local same-test siblings include `foo.c`, `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `non-pie-thread-local`. It exports stable symbol names; uses the C ABI; sets crate-type metadata, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- Exported symbol names and ABI signatures must stay aligned with native fixtures and linker expectations.

## Test/Build Signals

- The emitted artifact type and filename must match the crate attributes or harness-supplied `--crate-type` flags.
- Native symbol inspection or successful FFI linkage/execution confirms the ABI contract.
