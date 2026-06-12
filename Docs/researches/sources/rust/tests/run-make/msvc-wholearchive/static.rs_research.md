# Research: sources/rust/tests/run-make/msvc-wholearchive/static.rs

## Purpose

`sources/rust/tests/run-make/msvc-wholearchive/static.rs` is a Rust source fixture used by the `msvc-wholearchive` run-make case, a MSVC-specific linker regression test for msvc wholearchive. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- Functions/entry points: `hello`, `number`.
- Key macros: `println!`.

## Control Flow

The file exposes ABI-stable functions or imports foreign functions. Calls cross the Rust/native boundary using raw pointers, function pointers, or exported symbols, with checks embedded in the called side or harness.

## Dependencies

- C ABI symbols must be provided by sibling native fixtures or by the platform linker/runtime.
- Local same-test siblings include `c.c`, `dll.def`, `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `msvc-wholearchive`. It exports stable symbol names; uses the C ABI, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- Exported symbol names and ABI signatures must stay aligned with native fixtures and linker expectations.

## Test/Build Signals

- Native symbol inspection or successful FFI linkage/execution confirms the ABI contract.
