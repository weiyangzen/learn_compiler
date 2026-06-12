# Research: sources/rust/tests/run-make/raw-dylib-custom-dlltool/rmake.rs

## Purpose

`sources/rust/tests/run-make/raw-dylib-custom-dlltool/rmake.rs` is the run-make harness for the `raw-dylib-custom-dlltool` case, a raw-dylib import/linking test for raw dylib custom dlltool. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ only-windows`, `//@ only-gnu`, `//@ needs-dlltool`. It compiles or consumes local inputs `lib.rs`. It exercises crate-type selections `lib`. Notable rustc/linker flags include `-Cdlltool=script.cmd`. Harness calls observed: `rustc`, `run`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Run-make helper imports: `diff`, `rustc`.
- Harness APIs used in flow: `rustc`, `run`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation.

## Dependencies

- Run-make support helpers: `diff`, `rustc`.
- Local same-test siblings include `lib.rs`, `output.txt`.

## Integration Points

This is the integration driver for `raw-dylib-custom-dlltool`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
