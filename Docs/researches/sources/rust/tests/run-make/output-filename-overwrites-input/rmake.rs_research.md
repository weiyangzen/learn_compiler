# Research: sources/rust/tests/run-make/output-filename-overwrites-input/rmake.rs

## Purpose

`sources/rust/tests/run-make/output-filename-overwrites-input/rmake.rs` is the run-make harness for the `output-filename-overwrites-input` case, a run-make regression test for output filename overwrites input. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ ignore-cross-compile`. It compiles or consumes local inputs `foo`, `bar.rlib`, `foo.rs`. Harness calls observed: `rustc`, `run_fail`, `assert_stderr_contains`, `copy`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Run-make helper imports: `rfs`, `rustc`.
- Harness APIs used in flow: `rustc`, `run_fail`, `assert_stderr_contains`, `copy`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. Failure cases are explicit: `run_fail` and assertion helpers check exit codes, stderr/stdout fragments, or generated artifact sets.

## Dependencies

- Run-make support helpers: `rfs`, `rustc`.
- Local same-test siblings include `bar.rs`, `foo.rs`.

## Integration Points

This is the integration driver for `output-filename-overwrites-input`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.
- Diagnostics are part of the contract; wording or classification changes can break the test even when compilation behavior is otherwise correct.

## Test/Build Signals

- Expected failures must fail through `run_fail`, often with checked exit codes or stderr fragments.
- Compiler/linker diagnostics are validated through stderr assertions.
