# Research: sources/rust/tests/run-make/rlib-chain/rmake.rs

## Purpose

`sources/rust/tests/run-make/rlib-chain/rmake.rs` is the run-make harness for the `rlib-chain` case, a run-make regression test for rlib chain. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ ignore-cross-compile`. It compiles or consumes local inputs `m1.rs`, `m2.rs`, `m3.rs`, `m4.rs`. Harness calls observed: `rustc`, `run`, `remove_file`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Run-make helper imports: `rfs`, `run`, `rust_lib_name`, `rustc`.
- Harness APIs used in flow: `rustc`, `run`, `remove_file`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation.

## Dependencies

- Run-make support helpers: `rfs`, `run`, `rust_lib_name`, `rustc`.
- Local same-test siblings include `m1.rs`, `m2.rs`, `m3.rs`, `m4.rs`.

## Integration Points

This is the integration driver for `rlib-chain`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.
- Filesystem state is part of the scenario, so stale artifacts or path normalization changes can mask the intended regression.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
- Generated artifact presence, absence, and naming are checked through filesystem probes.
