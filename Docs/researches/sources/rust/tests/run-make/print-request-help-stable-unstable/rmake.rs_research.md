# Research: sources/rust/tests/run-make/print-request-help-stable-unstable/rmake.rs

## Purpose

`sources/rust/tests/run-make/print-request-help-stable-unstable/rmake.rs` is the run-make harness for the `print-request-help-stable-unstable` case, a run-make regression test for print request help stable unstable. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness calls observed: `rustc`, `run`, `run_fail`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Key macros: `assert!`.
- Run-make helper imports: `diff`, `rustc`, `similar`.
- Harness APIs used in flow: `rustc`, `run`, `run_fail`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation. Failure cases are explicit: `run_fail` and assertion helpers check exit codes, stderr/stdout fragments, or generated artifact sets.

## Dependencies

- Run-make support helpers: `diff`, `rustc`, `similar`.

## Integration Points

This is the integration driver for `print-request-help-stable-unstable`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.
- Diagnostics are part of the contract; wording or classification changes can break the test even when compilation behavior is otherwise correct.

## Test/Build Signals

- Expected failures must fail through `run_fail`, often with checked exit codes or stderr fragments.
- Built binaries are expected to run successfully when `run(...)` is present.
