# Research: sources/rust/tests/run-make/naked-symbol-visibility/rmake.rs

## Purpose

`sources/rust/tests/run-make/naked-symbol-visibility/rmake.rs` is the run-make harness for the `naked-symbol-visibility` case, a run-make regression test for naked symbol visibility. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ ignore-windows`, `//@ only-x86_64`, `//@ needs-target-std`, `//@ needs-crate-type: dylib`. It compiles or consumes local inputs `a_rust_dylib.rs`, `a_rust_dylib.rs`. Notable rustc/linker flags include `-Zshare-generics=no`, `-Zshare-generics=yes`. Harness calls observed: `rustc`, `run`.

## Important APIs/Data Structures

- Functions/entry points: `main`, `global_function`, `weak_function`, `not_exported`, `find_subsequence`, `find_dynamic_symbol`.
- Key macros: `assert_eq!`, `assert!`.
- Run-make helper imports: `dynamic_lib_name`, `rfs`, `rustc`.
- Harness APIs used in flow: `rustc`, `run`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation.

## Dependencies

- Run-make support helpers: `dynamic_lib_name`, `rfs`, `rustc`.
- C ABI symbols must be provided by sibling native fixtures or by the platform linker/runtime.
- Local same-test siblings include `a_rust_dylib.rs`.

## Integration Points

This is the integration driver for `naked-symbol-visibility`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
