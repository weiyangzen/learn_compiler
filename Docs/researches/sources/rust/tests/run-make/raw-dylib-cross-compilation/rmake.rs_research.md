# Research: sources/rust/tests/run-make/raw-dylib-cross-compilation/rmake.rs

## Purpose

`sources/rust/tests/run-make/raw-dylib-cross-compilation/rmake.rs` is the run-make harness for the `raw-dylib-cross-compilation` case, a raw-dylib import/linking test for raw dylib cross compilation. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ ignore-i686-pc-windows-gnu`, `//@ needs-dlltool`. It compiles or consumes local inputs `lib.rs`, `lib.rs`. It exercises crate-type selections `lib`, `lib`. Notable rustc/linker flags include `-a`, `-a`. Harness calls observed: `rustc`, `run`, `assert_stdout_contains`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Run-make helper imports: `llvm_objdump`, `rust_lib_name`, `rustc`.
- Harness APIs used in flow: `rustc`, `run`, `assert_stdout_contains`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation. Failure cases are explicit: `run_fail` and assertion helpers check exit codes, stderr/stdout fragments, or generated artifact sets.

## Dependencies

- Run-make support helpers: `llvm_objdump`, `rust_lib_name`, `rustc`.
- Local same-test siblings include `lib.rs`.

## Integration Points

This is the integration driver for `raw-dylib-cross-compilation`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
- Stdout is part of the oracle for print/help/linker-output tests.
