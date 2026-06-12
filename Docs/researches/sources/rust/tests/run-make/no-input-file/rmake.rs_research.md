# Research: sources/rust/tests/run-make/no-input-file/rmake.rs

## Purpose

`sources/rust/tests/run-make/no-input-file/rmake.rs` is the run-make harness for the `no-input-file` case, a negative or edge-case compiler behavior test for no input file. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness calls observed: `rustc`, `run_fail`, `assert_stderr_equals`, `assert_exit_code`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Run-make helper imports: `rustc`.
- Harness APIs used in flow: `rustc`, `run_fail`, `assert_stderr_equals`, `assert_exit_code`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. Failure cases are explicit: `run_fail` and assertion helpers check exit codes, stderr/stdout fragments, or generated artifact sets.

## Dependencies

- Run-make support helpers: `rustc`.

## Integration Points

This is the integration driver for `no-input-file`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- Diagnostics are part of the contract; wording or classification changes can break the test even when compilation behavior is otherwise correct.

## Test/Build Signals

- Expected failures must fail through `run_fail`, often with checked exit codes or stderr fragments.
- Compiler/linker diagnostics are validated through stderr assertions.
