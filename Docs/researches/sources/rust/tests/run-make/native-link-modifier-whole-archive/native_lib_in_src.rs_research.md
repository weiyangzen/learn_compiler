# Research: sources/rust/tests/run-make/native-link-modifier-whole-archive/native_lib_in_src.rs

## Purpose

`sources/rust/tests/run-make/native-link-modifier-whole-archive/native_lib_in_src.rs` is a Rust source fixture used by the `native-link-modifier-whole-archive` run-make case, a native-library linking modifier test for native link modifier whole archive. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- Functions/entry points: `hello`.
- Native link attributes: `
    name = "c_static_lib_with_constructor",
    kind = "static",
    modifiers = "-bundle,+whole-archive"
`.

## Control Flow

The file exposes ABI-stable functions or imports foreign functions. Calls cross the Rust/native boundary using raw pointers, function pointers, or exported symbols, with checks embedded in the called side or harness.

## Dependencies

- Standard library modules are used where the source imports `std` APIs for memory casts, atomics, files, paths, environment, or process assertions.
- Native libraries requested through `#[link]`: `
    name = "c_static_lib_with_constructor",
    kind = "static",
    modifiers = "-bundle,+whole-archive"
`.
- C ABI symbols must be provided by sibling native fixtures or by the platform linker/runtime.
- Local same-test siblings include `c_static_lib_with_constructor.cpp`, `directly_linked.rs`, `directly_linked_test_minus_whole_archive.rs`, `directly_linked_test_plus_whole_archive.rs`, `indirectly_linked.rs`, `indirectly_linked_via_attr.rs`, `rlib_with_cmdline_native_lib.rs`, `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `native-link-modifier-whole-archive`. It uses the C ABI, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- Exported symbol names and ABI signatures must stay aligned with native fixtures and linker expectations.

## Test/Build Signals

- Native symbol inspection or successful FFI linkage/execution confirms the ABI contract.
