# Research: sources/rust/tests/run-make/raw-dylib-inline-cross-dylib/lib_wrapper.rs

## Purpose

`sources/rust/tests/run-make/raw-dylib-inline-cross-dylib/lib_wrapper.rs` is a Rust source fixture used by the `raw-dylib-inline-cross-dylib` run-make case, a raw-dylib import/linking test for raw dylib inline cross dylib. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- External crate edges: `raw_dylib_test`.
- Functions/entry points: `inline_library_function_calls_inline`.

## Control Flow

There is no complex runtime flow; the important behavior is crate resolution at compile/link time through the declared `extern crate` dependencies.

## Dependencies

- Rust crates: `raw_dylib_test`.
- Local same-test siblings include `driver.rs`, `extern_1.c`, `extern_2.c`, `lib.rs`, `output.txt`, `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `raw-dylib-inline-cross-dylib`. It imports `raw_dylib_test`, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- The main risk is semantic drift: small-looking changes can remove the exact symbol reference, crate attribute, or dependency edge that the harness is trying to exercise.

## Test/Build Signals

- Successful compilation and expected crate resolution are the main signals.
