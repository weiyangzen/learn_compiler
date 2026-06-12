# Research: sources/rust/tests/run-make/raw-dylib-elf-verbatim/rmake.rs

## Purpose

`sources/rust/tests/run-make/raw-dylib-elf-verbatim/rmake.rs` is the run-make harness for the `raw-dylib-elf-verbatim` case, a raw-dylib import/linking test for raw dylib elf verbatim. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ only-elf`, `//@ ignore-cross-compile: Runs a binary.`, `//@ needs-dynamic-linking`, `//@ only-gnu`, `//@ only-x86_64`. It compiles or consumes local inputs `main.rs`. It exercises crate-type selections `bin`. Harness calls observed: `rustc`, `run`, `rename`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Run-make helper imports: `build_native_dynamic_lib`, `cwd`, `diff`, `rfs`, `run`, `rustc`.
- Harness APIs used in flow: `rustc`, `run`, `rename`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation.

## Dependencies

- Run-make support helpers: `build_native_dynamic_lib`, `cwd`, `diff`, `rfs`, `run`, `rustc`.
- Local same-test siblings include `library.c`, `main.rs`, `output.txt`.

## Integration Points

This is the integration driver for `raw-dylib-elf-verbatim`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.
- Filesystem state is part of the scenario, so stale artifacts or path normalization changes can mask the intended regression.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
