# Research: sources/rust/tests/run-make/native-lib-alt-naming/rmake.rs

## Purpose

`sources/rust/tests/run-make/native-lib-alt-naming/rmake.rs` is the run-make harness for the `native-lib-alt-naming` case, a native-library linking modifier test for native lib alt naming. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ ignore-cross-compile`. It compiles or consumes local inputs `native.rs`, `rust.rs`, `rust.rs`. It exercises crate-type selections `staticlib`, `rlib`, `bin`. Notable rustc/linker flags include `-lstatic=native`, `-lstatic=native`. Harness calls observed: `rustc`, `run`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Data/module items: structs none declared directly; enums none declared directly; statics `libraries`; modules none declared directly.
- Run-make helper imports: `rustc`.
- Harness APIs used in flow: `rustc`, `run`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation.

## Dependencies

- Run-make support helpers: `rustc`.
- Local same-test siblings include `native.rs`, `rust.rs`.

## Integration Points

This is the integration driver for `native-lib-alt-naming`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
