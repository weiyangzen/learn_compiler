# Research: sources/rust/tests/run-make/native-link-modifier-verbatim-linker/rmake.rs

## Purpose

`sources/rust/tests/run-make/native-link-modifier-verbatim-linker/rmake.rs` is the run-make harness for the `native-link-modifier-verbatim-linker` case, a native-library linking modifier test for native link modifier verbatim linker. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ ignore-cross-compile`, `//@ ignore-apple`, `//@ ignore-wasm`. It compiles or consumes local inputs `local_native_dep.rs`, `main.rs`, `local_native_dep.rs`, `local_native_dep.rs`, `local_native_dep.rs`, `main.rs`. It exercises crate-type selections `staticlib`, `staticlib`, `staticlib`, `staticlib`. Notable rustc/linker flags include `-lstatic:+verbatim=local_some_strange_name.ext`, `-lstatic:+verbatim=local_native_dep`. Harness calls observed: `rustc`, `run`, `run_fail`, `assert_stderr_contains`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Run-make helper imports: `rustc`.
- Harness APIs used in flow: `rustc`, `run`, `run_fail`, `assert_stderr_contains`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation. Failure cases are explicit: `run_fail` and assertion helpers check exit codes, stderr/stdout fragments, or generated artifact sets.

## Dependencies

- Run-make support helpers: `rustc`.
- Local same-test siblings include `local_native_dep.rs`, `main.rs`.

## Integration Points

This is the integration driver for `native-link-modifier-verbatim-linker`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.
- Diagnostics are part of the contract; wording or classification changes can break the test even when compilation behavior is otherwise correct.

## Test/Build Signals

- Expected failures must fail through `run_fail`, often with checked exit codes or stderr fragments.
- Built binaries are expected to run successfully when `run(...)` is present.
- Compiler/linker diagnostics are validated through stderr assertions.
