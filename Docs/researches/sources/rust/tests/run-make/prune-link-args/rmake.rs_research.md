# Research: sources/rust/tests/run-make/prune-link-args/rmake.rs

## Purpose

`sources/rust/tests/run-make/prune-link-args/rmake.rs` is the run-make harness for the `prune-link-args` case, a run-make regression test for prune link args. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ ignore-cross-compile`, `//@ ignore-windows-gnu`. It compiles or consumes local inputs `empty.rs`. Notable rustc/linker flags include `-Clink-args=-lc `. Harness calls observed: `rustc`, `run`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Run-make helper imports: `rustc`.
- Harness APIs used in flow: `rustc`, `run`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation.

## Dependencies

- Run-make support helpers: `rustc`.
- Local same-test siblings include `empty.rs`.

## Integration Points

This is the integration driver for `prune-link-args`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
