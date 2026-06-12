# Research: sources/rust/tests/run-make/raw-dylib-stdcall-ordinal/rmake.rs

## Purpose

`sources/rust/tests/run-make/raw-dylib-stdcall-ordinal/rmake.rs` is the run-make harness for the `raw-dylib-stdcall-ordinal` case, a raw-dylib import/linking test for raw dylib stdcall ordinal. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ only-x86`, `//@ only-windows`. It compiles or consumes local inputs `lib.rs`, `driver.rs`, `exporter.c`, `exporter.obj`, `exporter.c`, `exporter.obj`. It exercises crate-type selections `lib`, `bin`. Notable rustc/linker flags include `-c`, `exporter-msvc.def`, `-v`, `-c`, `exporter-gnu.def`, `-shared`. Harness calls observed: `rustc`, `cc`, `run`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Run-make helper imports: `cc`, `diff`, `is_windows_msvc`, `run`, `rustc`.
- Harness APIs used in flow: `rustc`, `cc`, `run`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. Native compilation or direct linker commands are interleaved with Rust compilation where the regression depends on external objects, archives, DLLs, or platform linkers. When the built binary is part of the signal, the harness executes it and treats process success/output as validation.

## Dependencies

- Run-make support helpers: `cc`, `diff`, `is_windows_msvc`, `run`, `rustc`.
- Local same-test siblings include `driver.rs`, `expected_output.txt`, `exporter-gnu.def`, `exporter-msvc.def`, `exporter.c`, `lib.rs`.

## Integration Points

This is the integration driver for `raw-dylib-stdcall-ordinal`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
