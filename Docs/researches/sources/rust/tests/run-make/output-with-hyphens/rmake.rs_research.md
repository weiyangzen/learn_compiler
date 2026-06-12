# Research: sources/rust/tests/run-make/output-with-hyphens/rmake.rs

## Purpose

`sources/rust/tests/run-make/output-with-hyphens/rmake.rs` is the run-make harness for the `output-with-hyphens` case, a run-make regression test for output with hyphens. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ ignore-cross-compile`. It compiles or consumes local inputs `foo-bar.rs`, `foo-bar.rs`. It exercises crate-type selections `bin`, `lib`. Harness calls observed: `rustc`, `run`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Key macros: `assert!`.
- Run-make helper imports: `bin_name`, `path`, `rust_lib_name`, `rustc`.
- Harness APIs used in flow: `rustc`, `run`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation.

## Dependencies

- Run-make support helpers: `bin_name`, `path`, `rust_lib_name`, `rustc`.
- Local same-test siblings include `foo-bar.rs`.

## Integration Points

This is the integration driver for `output-with-hyphens`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
