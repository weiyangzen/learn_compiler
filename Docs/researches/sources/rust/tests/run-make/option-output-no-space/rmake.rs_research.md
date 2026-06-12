# Research: sources/rust/tests/run-make/option-output-no-space/rmake.rs

## Purpose

`sources/rust/tests/run-make/option-output-no-space/rmake.rs` is the run-make harness for the `option-output-no-space` case, a run-make regression test for option output no space. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ ignore-cross-compile`. It compiles or consumes local inputs `main.rs`, `main.rs`, `main.rs`, `main.rs`, `main.rs`, `main.rs`, `main.rs`, `main.rs`, `main.rs`, `main.rs`; plus 1 more. Notable rustc/linker flags include `-optimize`, `-o0`, `-o1`, `-out-dir`, `-opt_level`, `-opt-level`, `-overflow-checks`, `-oom`, `-o`, `ptimize`, `--out-dir`, `xxx`, `-o`, `out-dir`. Harness calls observed: `rustc`, `run`, `assert_stderr_contains`, `assert_stderr_equals`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Run-make helper imports: `rustc`.
- Harness APIs used in flow: `rustc`, `run`, `assert_stderr_contains`, `assert_stderr_equals`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation. Failure cases are explicit: `run_fail` and assertion helpers check exit codes, stderr/stdout fragments, or generated artifact sets.

## Dependencies

- Run-make support helpers: `rustc`.
- Local same-test siblings include `main.rs`.

## Integration Points

This is the integration driver for `option-output-no-space`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.
- Diagnostics are part of the contract; wording or classification changes can break the test even when compilation behavior is otherwise correct.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
- Compiler/linker diagnostics are validated through stderr assertions.
