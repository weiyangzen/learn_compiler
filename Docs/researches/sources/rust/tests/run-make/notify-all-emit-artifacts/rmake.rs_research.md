# Research: sources/rust/tests/run-make/notify-all-emit-artifacts/rmake.rs

## Purpose

`sources/rust/tests/run-make/notify-all-emit-artifacts/rmake.rs` is the run-make harness for the `notify-all-emit-artifacts` case, a run-make regression test for notify all emit artifacts. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ needs-target-std`. It compiles or consumes local inputs `lib.rs`, `lib.rs`. Harness calls observed: `rustc`, `run`.

## Important APIs/Data Structures

- External crate edges: `run_make_support`.
- Functions/entry points: `main`.
- Key macros: `assert!`.
- Run-make helper imports: `cwd`, `rustc`.
- Harness APIs used in flow: `rustc`, `run`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation.

## Dependencies

- Rust crates: `run_make_support`.
- Run-make support helpers: `cwd`, `rustc`.
- Local same-test siblings include `lib.rs`.

## Integration Points

This is the integration driver for `notify-all-emit-artifacts`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.
- Filesystem state is part of the scenario, so stale artifacts or path normalization changes can mask the intended regression.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
