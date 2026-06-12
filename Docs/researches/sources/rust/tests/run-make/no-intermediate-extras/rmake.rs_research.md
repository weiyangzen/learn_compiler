# Research: sources/rust/tests/run-make/no-intermediate-extras/rmake.rs

## Purpose

`sources/rust/tests/run-make/no-intermediate-extras/rmake.rs` is the run-make harness for the `no-intermediate-extras` case, a negative or edge-case compiler behavior test for no intermediate extras. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ ignore-cross-compile`. It compiles or consumes local inputs `foo.rs`. It exercises crate-type selections `rlib`. Notable rustc/linker flags include `--test`. Harness calls observed: `rustc`, `run`, `remove_file`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Key macros: `assert!`.
- Run-make helper imports: `rustc`.
- Harness APIs used in flow: `rustc`, `run`, `remove_file`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation.

## Dependencies

- Standard library modules are used where the source imports `std` APIs for memory casts, atomics, files, paths, environment, or process assertions.
- Run-make support helpers: `rustc`.
- Local same-test siblings include `foo.rs`.

## Integration Points

This is the integration driver for `no-intermediate-extras`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.
- Filesystem state is part of the scenario, so stale artifacts or path normalization changes can mask the intended regression.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
- Generated artifact presence, absence, and naming are checked through filesystem probes.
