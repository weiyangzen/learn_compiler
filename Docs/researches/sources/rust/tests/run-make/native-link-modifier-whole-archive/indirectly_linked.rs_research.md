# Research: sources/rust/tests/run-make/native-link-modifier-whole-archive/indirectly_linked.rs

## Purpose

`sources/rust/tests/run-make/native-link-modifier-whole-archive/indirectly_linked.rs` is a Rust executable fixture used by the `native-link-modifier-whole-archive` run-make case, a native-library linking modifier test for native link modifier whole archive. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- External crate edges: `rlib_with_cmdline_native_lib`.
- Functions/entry points: `main`.

## Control Flow

Execution starts in `main`; it either performs a minimal no-op body for link/output validation or calls local/extern functions so the harness can prove the expected dependency was selected and linked.

## Dependencies

- Rust crates: `rlib_with_cmdline_native_lib`.
- Local same-test siblings include `c_static_lib_with_constructor.cpp`, `directly_linked.rs`, `directly_linked_test_minus_whole_archive.rs`, `directly_linked_test_plus_whole_archive.rs`, `indirectly_linked_via_attr.rs`, `native_lib_in_src.rs`, `rlib_with_cmdline_native_lib.rs`, `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `native-link-modifier-whole-archive`. It imports `rlib_with_cmdline_native_lib`, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- The main risk is semantic drift: small-looking changes can remove the exact symbol reference, crate attribute, or dependency edge that the harness is trying to exercise.

## Test/Build Signals

- The fixture should compile as an executable when selected by `rmake.rs`; runtime success is meaningful if the harness runs it.
