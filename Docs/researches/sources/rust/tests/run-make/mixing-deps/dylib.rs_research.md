# Research: sources/rust/tests/run-make/mixing-deps/dylib.rs

## Purpose

`sources/rust/tests/run-make/mixing-deps/dylib.rs` is a Rust dylib fixture used by the `mixing-deps` run-make case, a linkage-format compatibility test for mixing deps. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- Crate-level attributes: `crate_type = "dylib"`.
- External crate edges: `both`.
- Functions/entry points: `addr`.

## Control Flow

There is no complex runtime flow; the important behavior is crate resolution at compile/link time through the declared `extern crate` dependencies.

## Dependencies

- Rust crates: `both`.
- Standard library modules are used where the source imports `std` APIs for memory casts, atomics, files, paths, environment, or process assertions.
- Local same-test siblings include `both.rs`, `prog.rs`, `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `mixing-deps`. It imports `both`; sets crate-type metadata, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- Unsafe pointer or ABI operations rely on exact representation and calling-convention behavior.

## Test/Build Signals

- The emitted artifact type and filename must match the crate attributes or harness-supplied `--crate-type` flags.
