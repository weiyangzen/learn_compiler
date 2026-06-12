# Research: sources/rust/tests/run-make/parallel-rustc-no-overwrite/rmake.rs

## Purpose

`sources/rust/tests/run-make/parallel-rustc-no-overwrite/rmake.rs` is the run-make harness for the `parallel-rustc-no-overwrite` case, a run-make regression test for parallel rustc no overwrite. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ needs-target-std`. It compiles or consumes local inputs `lib.rs`, `lib.rs`. It exercises crate-type selections `lib`, `staticlib`. Notable rustc/linker flags include `-Ztemps-dir=temp1`, `-Ztemps-dir=temp2`. Harness calls observed: `rustc`, `run`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Run-make helper imports: `rfs`, `rustc`.
- Harness APIs used in flow: `rustc`, `run`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation.

## Dependencies

- Standard library modules are used where the source imports `std` APIs for memory casts, atomics, files, paths, environment, or process assertions.
- Run-make support helpers: `rfs`, `rustc`.

## Integration Points

This is the integration driver for `parallel-rustc-no-overwrite`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
