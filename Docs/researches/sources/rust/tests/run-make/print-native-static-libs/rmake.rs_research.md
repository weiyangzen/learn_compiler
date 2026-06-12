# Research: sources/rust/tests/run-make/print-native-static-libs/rmake.rs

## Purpose

`sources/rust/tests/run-make/print-native-static-libs/rmake.rs` is the run-make harness for the `print-native-static-libs` case, a native-library linking modifier test for print native static libs. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ ignore-cross-compile`, `//@ ignore-wasm`. It compiles or consumes local inputs `bar.rs`, `foo.rs`. It exercises crate-type selections `rlib`, `staticlib`. Notable rustc/linker flags include `-lbar_cli`, `-lfoo_cli`, `-lfoo_cli`. Harness calls observed: `rustc`, `run`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Key macros: `assert_eq!`, `assert!`.
- Run-make helper imports: `is_windows_msvc`, `rustc`.
- Harness APIs used in flow: `rustc`, `run`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation.

## Dependencies

- Run-make support helpers: `is_windows_msvc`, `rustc`.
- Local same-test siblings include `bar.rs`, `foo.rs`.

## Integration Points

This is the integration driver for `print-native-static-libs`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
