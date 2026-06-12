# Research: sources/rust/tests/run-make/moved-src-dir-fingerprint-ice/rmake.rs

## Purpose

`sources/rust/tests/run-make/moved-src-dir-fingerprint-ice/rmake.rs` is the run-make harness for the `moved-src-dir-fingerprint-ice` case, a run-make regression test for moved src dir fingerprint ice. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ ignore-cross-compile`. It compiles or consumes local inputs `my_lib.rs`, `main.rs`, `my_lib.rs`, `main.rs`. It exercises crate-type selections `lib`, `lib`. Harness calls observed: `rustc`, `run`, `create_dir`, `rename`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Run-make helper imports: `rfs`, `rust_lib_name`, `rustc`.
- Harness APIs used in flow: `rustc`, `run`, `create_dir`, `rename`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation.

## Dependencies

- Standard library modules are used where the source imports `std` APIs for memory casts, atomics, files, paths, environment, or process assertions.
- Run-make support helpers: `rfs`, `rust_lib_name`, `rustc`.
- Local same-test siblings include `main.rs`, `my_lib.rs`.

## Integration Points

This is the integration driver for `moved-src-dir-fingerprint-ice`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.
- Filesystem state is part of the scenario, so stale artifacts or path normalization changes can mask the intended regression.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
