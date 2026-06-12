# Research: sources/rust/tests/run-make/mte-ffi/rmake.rs

## Purpose

`sources/rust/tests/run-make/mte-ffi/rmake.rs` is the run-make harness for the `mte-ffi` case, a AArch64 memory-tagging FFI preservation test. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ ignore-test (FIXME #141600)`, `//@ only-aarch64-unknown-linux-gnu`. Harness calls observed: `rustc`, `run`.

## Important APIs/Data Structures

- Functions/entry points: `main`, `run_test`.
- Key macros: `println!`.
- Run-make helper imports: `dynamic_lib_name`, `extra_c_flags`, `gcc`, `run`, `rustc`, `target`.
- Harness APIs used in flow: `rustc`, `run`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation.

## Dependencies

- Run-make support helpers: `dynamic_lib_name`, `extra_c_flags`, `gcc`, `run`, `rustc`, `target`.
- Local same-test siblings include `bar.h`, `bar_float.c`, `bar_function.c`, `bar_int.c`, `bar_string.c`, `foo_float.rs`, `foo_function.rs`, `foo_int.rs`, `foo_string.rs`.

## Integration Points

This is the integration driver for `mte-ffi`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
