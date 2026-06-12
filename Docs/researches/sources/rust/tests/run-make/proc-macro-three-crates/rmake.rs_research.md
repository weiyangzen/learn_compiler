# Research: sources/rust/tests/run-make/proc-macro-three-crates/rmake.rs

## Purpose

`sources/rust/tests/run-make/proc-macro-three-crates/rmake.rs` is the run-make harness for the `proc-macro-three-crates` case, a run-make regression test for proc macro three crates. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ ignore-cross-compile`, `//@ needs-crate-type: proc-macro`, `//@ ignore-musl (FIXME: can't find `-lunwind`)`. It compiles or consumes local inputs `a.rs`, `b.rs`, `c.rs`. Harness calls observed: `rustc`, `bare_rustc`, `run`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Run-make helper imports: `bare_rustc`, `cwd`, `rust_lib_name`, `rustc`.
- Harness APIs used in flow: `rustc`, `bare_rustc`, `run`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation.

## Dependencies

- Run-make support helpers: `bare_rustc`, `cwd`, `rust_lib_name`, `rustc`.
- Local same-test siblings include `a.rs`, `b.rs`, `c.rs`.

## Integration Points

This is the integration driver for `proc-macro-three-crates`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
