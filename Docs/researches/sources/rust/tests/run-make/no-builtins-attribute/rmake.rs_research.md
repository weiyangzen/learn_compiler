# Research: sources/rust/tests/run-make/no-builtins-attribute/rmake.rs

## Purpose

`sources/rust/tests/run-make/no-builtins-attribute/rmake.rs` is the run-make harness for the `no-builtins-attribute` case, a negative or edge-case compiler behavior test for no builtins attribute. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ needs-target-std`. It compiles or consumes local inputs `no_builtins.rs`, `main.rs`. Harness calls observed: `rustc`, `run`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Run-make helper imports: `llvm_filecheck`, `rfs`, `rustc`.
- Harness APIs used in flow: `rustc`, `run`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation.

## Dependencies

- Run-make support helpers: `llvm_filecheck`, `rfs`, `rustc`.
- Local same-test siblings include `filecheck.main.txt`, `main.rs`, `no_builtins.rs`.

## Integration Points

This is the integration driver for `no-builtins-attribute`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
