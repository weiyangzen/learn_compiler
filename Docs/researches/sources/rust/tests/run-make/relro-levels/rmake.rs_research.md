# Research: sources/rust/tests/run-make/relro-levels/rmake.rs

## Purpose

`sources/rust/tests/run-make/relro-levels/rmake.rs` is the run-make harness for the `relro-levels` case, a run-make regression test for relro levels. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ only-linux`, `//@ ignore-cross-compile`. It compiles or consumes local inputs `hello.rs`, `hello`, `hello`, `hello`, `hello`. Harness calls observed: `rustc`, `run`, `assert_stdout_contains`.

## Important APIs/Data Structures

- Functions/entry points: `compile`, `main`.
- Run-make helper imports: `llvm_readobj`, `rustc`.
- Harness APIs used in flow: `rustc`, `run`, `assert_stdout_contains`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation. Failure cases are explicit: `run_fail` and assertion helpers check exit codes, stderr/stdout fragments, or generated artifact sets.

## Dependencies

- Run-make support helpers: `llvm_readobj`, `rustc`.
- Local same-test siblings include `hello.rs`.

## Integration Points

This is the integration driver for `relro-levels`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
- Stdout is part of the oracle for print/help/linker-output tests.
