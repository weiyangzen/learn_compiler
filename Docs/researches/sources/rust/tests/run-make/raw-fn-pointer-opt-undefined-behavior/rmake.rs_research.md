# Research: sources/rust/tests/run-make/raw-fn-pointer-opt-undefined-behavior/rmake.rs

## Purpose

`sources/rust/tests/run-make/raw-fn-pointer-opt-undefined-behavior/rmake.rs` is the run-make harness for the `raw-fn-pointer-opt-undefined-behavior` case, a run-make regression test for raw fn pointer opt undefined behavior. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ ignore-cross-compile`. It compiles or consumes local inputs `foo.rs`. Harness calls observed: `rustc`, `run`, `assert_stdout_equals`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Key macros: `assert_eq!`.
- Run-make helper imports: `run`, `rustc`.
- Harness APIs used in flow: `rustc`, `run`, `assert_stdout_equals`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation. Failure cases are explicit: `run_fail` and assertion helpers check exit codes, stderr/stdout fragments, or generated artifact sets.

## Dependencies

- Run-make support helpers: `run`, `rustc`.
- Local same-test siblings include `foo.rs`.

## Integration Points

This is the integration driver for `raw-fn-pointer-opt-undefined-behavior`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
- Stdout is part of the oracle for print/help/linker-output tests.
