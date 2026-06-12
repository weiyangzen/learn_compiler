# Research: sources/rust/tests/run-make/raw-dylib-import-name-type/rmake.rs

## Purpose

`sources/rust/tests/run-make/raw-dylib-import-name-type/rmake.rs` is the run-make harness for the `raw-dylib-import-name-type` case, a raw-dylib import/linking test for raw dylib import name type. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ only-x86`, `//@ only-windows`. It compiles or consumes local inputs `driver.rs`, `extern.c`, `extern.obj`, `extern.c`, `extern.obj`. It exercises crate-type selections `bin`. Notable rustc/linker flags include `-c`, `extern.msvc.def`, `-v`, `-c`, `extern.gnu.def`. Harness calls observed: `rustc`, `cc`, `run`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Run-make helper imports: `cc`, `diff`, `is_windows_msvc`, `run`, `rustc`.
- Harness APIs used in flow: `rustc`, `cc`, `run`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. Native compilation or direct linker commands are interleaved with Rust compilation where the regression depends on external objects, archives, DLLs, or platform linkers. When the built binary is part of the signal, the harness executes it and treats process success/output as validation.

## Dependencies

- Run-make support helpers: `cc`, `diff`, `is_windows_msvc`, `run`, `rustc`.
- Local same-test siblings include `driver.rs`, `extern.c`, `extern.gnu.def`, `extern.msvc.def`, `output.txt`.

## Integration Points

This is the integration driver for `raw-dylib-import-name-type`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
