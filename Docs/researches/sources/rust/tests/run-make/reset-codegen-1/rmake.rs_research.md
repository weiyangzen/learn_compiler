# Research: sources/rust/tests/run-make/reset-codegen-1/rmake.rs

## Purpose

`sources/rust/tests/run-make/reset-codegen-1/rmake.rs` is the run-make harness for the `reset-codegen-1` case, a run-make regression test for reset codegen 1. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ ignore-cross-compile`. It compiles or consumes local inputs `foo.rs`. Harness calls observed: `rustc`, `run`.

## Important APIs/Data Structures

- Functions/entry points: `compile`, `main`.
- Key macros: `assert!`.
- Run-make helper imports: `bin_name`, `path`, `rustc`.
- Harness APIs used in flow: `rustc`, `run`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation.

## Dependencies

- Run-make support helpers: `bin_name`, `path`, `rustc`.
- Local same-test siblings include `foo.rs`.

## Integration Points

This is the integration driver for `reset-codegen-1`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
