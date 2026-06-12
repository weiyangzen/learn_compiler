# Research: sources/rust/tests/run-make/return-non-c-like-enum-from-c/rmake.rs

## Purpose

`sources/rust/tests/run-make/return-non-c-like-enum-from-c/rmake.rs` is the run-make harness for the `return-non-c-like-enum-from-c` case, a run-make regression test for return non c like enum from c. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ ignore-cross-compile`. It compiles or consumes local inputs `nonclike.rs`. Notable rustc/linker flags include `-ltest`. Harness calls observed: `rustc`, `run`, `build_native_static_lib`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Data/module items: structs none declared directly; enums `variants`; statics none declared directly; modules none declared directly.
- Run-make helper imports: `build_native_static_lib`, `run`, `rustc`.
- Harness APIs used in flow: `rustc`, `run`, `build_native_static_lib`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. Native compilation or direct linker commands are interleaved with Rust compilation where the regression depends on external objects, archives, DLLs, or platform linkers. When the built binary is part of the signal, the harness executes it and treats process success/output as validation.

## Dependencies

- Run-make support helpers: `build_native_static_lib`, `run`, `rustc`.
- Local same-test siblings include `nonclike.rs`, `test.c`.

## Integration Points

This is the integration driver for `return-non-c-like-enum-from-c`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
