# Research: sources/rust/tests/run-make/pass-linker-flags-from-dep/rmake.rs

## Purpose

`sources/rust/tests/run-make/pass-linker-flags-from-dep/rmake.rs` is the run-make harness for the `pass-linker-flags-from-dep` case, a run-make regression test for pass linker flags from dep. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ needs-target-std`. It compiles or consumes local inputs `native_dep_1.rs`, `native_dep_2.rs`, `rust_dep_flag.rs`, `rust_dep_attr.rs`, `main.rs`, `main.rs`. It exercises crate-type selections `staticlib`, `staticlib`, `lib`, `lib`, `bin`, `bin`. Notable rustc/linker flags include `-lstatic:-bundle=native_dep_1`, `-llink-arg=some_flag`, `-lstatic:-bundle=native_dep_2`, `-Zunstable-options`. Harness calls observed: `rustc`, `run`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Key macros: `assert!`.
- Run-make helper imports: `regex`, `rust_lib_name`, `rustc`.
- Harness APIs used in flow: `rustc`, `run`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation.

## Dependencies

- Run-make support helpers: `regex`, `rust_lib_name`, `rustc`.
- Local same-test siblings include `main.rs`, `native_dep_1.rs`, `native_dep_2.rs`, `rust_dep_attr.rs`, `rust_dep_flag.rs`.

## Integration Points

This is the integration driver for `pass-linker-flags-from-dep`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
