# Research: sources/rust/tests/run-make/pass-linker-flags-from-dep/rust_dep_attr.rs

## Purpose

`sources/rust/tests/run-make/pass-linker-flags-from-dep/rust_dep_attr.rs` is a Rust source fixture used by the `pass-linker-flags-from-dep` run-make case, a run-make regression test for pass linker flags from dep. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- Crate-level attributes: `feature(link_arg_attribute)`.
- Functions/entry points: `foo`, `f`.
- Native link attributes: `kind = "static", name = "native_dep_1", modifiers = "-bundle"`, `kind = "link-arg", name = "some_flag"`, `kind = "static", name = "native_dep_2", modifiers = "-bundle"`.

## Control Flow

The file exposes ABI-stable functions or imports foreign functions. Calls cross the Rust/native boundary using raw pointers, function pointers, or exported symbols, with checks embedded in the called side or harness.

## Dependencies

- Native libraries requested through `#[link]`: `kind = "static", name = "native_dep_1", modifiers = "-bundle"`, `kind = "link-arg", name = "some_flag"`, `kind = "static", name = "native_dep_2", modifiers = "-bundle"`.
- C ABI symbols must be provided by sibling native fixtures or by the platform linker/runtime.
- Local same-test siblings include `main.rs`, `native_dep_1.rs`, `native_dep_2.rs`, `rmake.rs`, `rust_dep_flag.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `pass-linker-flags-from-dep`. It uses the C ABI, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- Unsafe pointer or ABI operations rely on exact representation and calling-convention behavior.
- Exported symbol names and ABI signatures must stay aligned with native fixtures and linker expectations.
- Unstable or low-level codegen features can be target-dependent and sensitive to backend changes.

## Test/Build Signals

- Native symbol inspection or successful FFI linkage/execution confirms the ABI contract.
