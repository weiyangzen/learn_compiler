# Research: sources/rust/tests/run-make/raw-dylib-alt-calling-convention/rmake.rs

## Purpose

`sources/rust/tests/run-make/raw-dylib-alt-calling-convention/rmake.rs` is the run-make harness for the `raw-dylib-alt-calling-convention` case, a raw-dylib import/linking test for raw dylib alt calling convention. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ only-x86`, `//@ only-windows`. It compiles or consumes local inputs `lib.rs`, `driver.rs`. It exercises crate-type selections `lib`, `bin`. Harness calls observed: `rustc`, `run`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Run-make helper imports: `build_native_dynamic_lib`, `diff`, `is_windows_msvc`, `run`, `run_with_args`, `rustc`.
- Harness APIs used in flow: `rustc`, `run`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation.

## Dependencies

- Run-make support helpers: `build_native_dynamic_lib`, `diff`, `is_windows_msvc`, `run`, `run_with_args`, `rustc`.
- Local same-test siblings include `driver.rs`, `extern.c`, `lib.rs`, `output.msvc.txt`, `output.txt`.

## Integration Points

This is the integration driver for `raw-dylib-alt-calling-convention`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
