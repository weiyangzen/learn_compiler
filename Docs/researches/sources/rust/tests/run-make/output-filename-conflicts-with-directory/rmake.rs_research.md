# Research: sources/rust/tests/run-make/output-filename-conflicts-with-directory/rmake.rs

## Purpose

`sources/rust/tests/run-make/output-filename-conflicts-with-directory/rmake.rs` is the run-make harness for the `output-filename-conflicts-with-directory` case, a run-make regression test for output filename conflicts with directory. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. It compiles or consumes local inputs `foo.rs`. Harness calls observed: `rustc`, `run_fail`, `assert_stderr_contains`, `create_dir`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Run-make helper imports: `rfs`, `rustc`.
- Harness APIs used in flow: `rustc`, `run_fail`, `assert_stderr_contains`, `create_dir`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. Failure cases are explicit: `run_fail` and assertion helpers check exit codes, stderr/stdout fragments, or generated artifact sets.

## Dependencies

- Run-make support helpers: `rfs`, `rustc`.
- Local same-test siblings include `foo.rs`.

## Integration Points

This is the integration driver for `output-filename-conflicts-with-directory`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- Diagnostics are part of the contract; wording or classification changes can break the test even when compilation behavior is otherwise correct.
- Filesystem state is part of the scenario, so stale artifacts or path normalization changes can mask the intended regression.

## Test/Build Signals

- Expected failures must fail through `run_fail`, often with checked exit codes or stderr fragments.
- Compiler/linker diagnostics are validated through stderr assertions.
