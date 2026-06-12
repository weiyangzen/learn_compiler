# Research: sources/rust/tests/run-make/msvc-wholearchive/rmake.rs

## Purpose

`sources/rust/tests/run-make/msvc-wholearchive/rmake.rs` is the run-make harness for the `msvc-wholearchive` case, a MSVC-specific linker regression test for msvc wholearchive. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ only-msvc`. It compiles or consumes local inputs `static.rs`, `c.c`. It exercises crate-type selections `staticlib`. Harness calls observed: `rustc`, `cc`, `cmd`, `run`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Run-make helper imports: `cc`, `cmd`, `env_var`, `extra_linker_flags`, `rustc`.
- Harness APIs used in flow: `rustc`, `cc`, `cmd`, `run`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. Native compilation or direct linker commands are interleaved with Rust compilation where the regression depends on external objects, archives, DLLs, or platform linkers. When the built binary is part of the signal, the harness executes it and treats process success/output as validation.

## Dependencies

- Standard library modules are used where the source imports `std` APIs for memory casts, atomics, files, paths, environment, or process assertions.
- Run-make support helpers: `cc`, `cmd`, `env_var`, `extra_linker_flags`, `rustc`.
- Local same-test siblings include `c.c`, `dll.def`, `static.rs`.

## Integration Points

This is the integration driver for `msvc-wholearchive`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- Platform specificity is high; linker names, stdout/stderr routing, and import-library behavior differ between MSVC, lld-link, and GNU-style tools.
- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
