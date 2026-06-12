# Research: sources/rust/tests/run-make/naked-dead-code-elimination/rmake.rs

## Purpose

`sources/rust/tests/run-make/naked-dead-code-elimination/rmake.rs` is the run-make harness for the `naked-dead-code-elimination` case, a run-make regression test for naked dead code elimination. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ ignore-cross-compile`, `//@ needs-asm-support`, `//@ needs-asm-mnemonic: RET`. It compiles or consumes local inputs `main.rs`, `main.rs`. Harness calls observed: `rustc`, `run`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Key macros: `assert_eq!`.
- Run-make helper imports: `bin_name`, `rustc`.
- Harness APIs used in flow: `rustc`, `run`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation.

## Dependencies

- Run-make support helpers: `bin_name`, `rustc`.
- Local same-test siblings include `main.rs`.

## Integration Points

This is the integration driver for `naked-dead-code-elimination`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
