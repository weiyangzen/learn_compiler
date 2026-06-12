# Research: sources/rust/tests/run-make/non-unicode-env/rmake.rs

## Purpose

`sources/rust/tests/run-make/non-unicode-env/rmake.rs` is the run-make harness for the `non-unicode-env` case, a run-make regression test for non unicode env. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ needs-target-std`. It compiles or consumes local inputs `non_unicode_env.rs`. Harness calls observed: `rustc`, `run_fail`, `assert_stderr_equals`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Run-make helper imports: `rfs`, `rustc`.
- Harness APIs used in flow: `rustc`, `run_fail`, `assert_stderr_equals`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. Failure cases are explicit: `run_fail` and assertion helpers check exit codes, stderr/stdout fragments, or generated artifact sets.

## Dependencies

- Standard library modules are used where the source imports `std` APIs for memory casts, atomics, files, paths, environment, or process assertions.
- Run-make support helpers: `rfs`, `rustc`.
- Local same-test siblings include `non_unicode_env.rs`.

## Integration Points

This is the integration driver for `non-unicode-env`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- Diagnostics are part of the contract; wording or classification changes can break the test even when compilation behavior is otherwise correct.

## Test/Build Signals

- Expected failures must fail through `run_fail`, often with checked exit codes or stderr fragments.
- Compiler/linker diagnostics are validated through stderr assertions.
