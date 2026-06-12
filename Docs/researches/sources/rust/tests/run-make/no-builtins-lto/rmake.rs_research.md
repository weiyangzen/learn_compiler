# Research: sources/rust/tests/run-make/no-builtins-lto/rmake.rs

## Purpose

`sources/rust/tests/run-make/no-builtins-lto/rmake.rs` is the run-make harness for the `no-builtins-lto` case, a negative or edge-case compiler behavior test for no builtins lto. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ ignore-cross-compile`. It compiles or consumes local inputs `no_builtins.rs`, `main.rs`. Notable rustc/linker flags include `-Clto`. Harness calls observed: `rustc`, `run`, `assert_stdout_contains`.

## Important APIs/Data Structures

- Crate-level attributes: `no_builtins`.
- Functions/entry points: `main`.
- Run-make helper imports: `rust_lib_name`, `rustc`.
- Harness APIs used in flow: `rustc`, `run`, `assert_stdout_contains`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation. Failure cases are explicit: `run_fail` and assertion helpers check exit codes, stderr/stdout fragments, or generated artifact sets.

## Dependencies

- Run-make support helpers: `rust_lib_name`, `rustc`.
- Local same-test siblings include `main.rs`, `no_builtins.rs`.

## Integration Points

This is the integration driver for `no-builtins-lto`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.
- LTO/PGO flows are sensitive to LLVM version, profiler runtime availability, and generated file naming.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
- Stdout is part of the oracle for print/help/linker-output tests.
