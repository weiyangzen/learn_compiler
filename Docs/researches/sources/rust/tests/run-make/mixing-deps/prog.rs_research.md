# Research: sources/rust/tests/run-make/mixing-deps/prog.rs

## Purpose

`sources/rust/tests/run-make/mixing-deps/prog.rs` is a Rust executable fixture used by the `mixing-deps` run-make case, a linkage-format compatibility test for mixing deps. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- External crate edges: `both`, `dylib`.
- Functions/entry points: `main`.
- Key macros: `assert_eq!`.

## Control Flow

Execution starts in `main`; it either performs a minimal no-op body for link/output validation or calls local/extern functions so the harness can prove the expected dependency was selected and linked.

## Dependencies

- Rust crates: `both`, `dylib`.
- Standard library modules are used where the source imports `std` APIs for memory casts, atomics, files, paths, environment, or process assertions.
- Local same-test siblings include `both.rs`, `dylib.rs`, `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `mixing-deps`. It imports `both`, `dylib`, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- Unsafe pointer or ABI operations rely on exact representation and calling-convention behavior.

## Test/Build Signals

- The fixture should compile as an executable when selected by `rmake.rs`; runtime success is meaningful if the harness runs it.
