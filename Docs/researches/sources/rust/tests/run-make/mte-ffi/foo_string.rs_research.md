# Research: sources/rust/tests/run-make/mte-ffi/foo_string.rs

## Purpose

`sources/rust/tests/run-make/mte-ffi/foo_string.rs` is a Rust cdylib fixture used by the `mte-ffi` run-make case, a AArch64 memory-tagging FFI preservation test. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- Crate-level attributes: `crate_type = "cdylib"`, `crate_name = "foo"`.
- Functions/entry points: `bar`, `foo`.
- Key macros: `assert_eq!`, `asm!`.

## Control Flow

The file exposes ABI-stable functions or imports foreign functions. Calls cross the Rust/native boundary using raw pointers, function pointers, or exported symbols, with checks embedded in the called side or harness.

## Dependencies

- Standard library modules are used where the source imports `std` APIs for memory casts, atomics, files, paths, environment, or process assertions.
- C ABI symbols must be provided by sibling native fixtures or by the platform linker/runtime.
- Local same-test siblings include `bar.h`, `bar_float.c`, `bar_function.c`, `bar_int.c`, `bar_string.c`, `foo_float.rs`, `foo_function.rs`, `foo_int.rs`, `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `mte-ffi`. It exports stable symbol names; uses the C ABI; sets crate-type metadata, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- Unsafe pointer or ABI operations rely on exact representation and calling-convention behavior.
- Exported symbol names and ABI signatures must stay aligned with native fixtures and linker expectations.

## Test/Build Signals

- The emitted artifact type and filename must match the crate attributes or harness-supplied `--crate-type` flags.
- Native symbol inspection or successful FFI linkage/execution confirms the ABI contract.
