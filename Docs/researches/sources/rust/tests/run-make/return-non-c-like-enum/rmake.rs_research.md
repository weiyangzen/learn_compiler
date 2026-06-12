# Research: sources/rust/tests/run-make/return-non-c-like-enum/rmake.rs

## Purpose

`sources/rust/tests/run-make/return-non-c-like-enum/rmake.rs` is the run-make harness for the `return-non-c-like-enum` case, a run-make regression test for return non c like enum. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ ignore-cross-compile`. It compiles or consumes local inputs `nonclike.rs`, `test.c`. It exercises crate-type selections `staticlib`. Harness calls observed: `rustc`, `cc`, `run`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Data/module items: structs none declared directly; enums `variants`; statics none declared directly; modules none declared directly.
- Run-make helper imports: `cc`, `extra_c_flags`, `extra_cxx_flags`, `run`, `rustc`, `static_lib_name`.
- Harness APIs used in flow: `rustc`, `cc`, `run`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. Native compilation or direct linker commands are interleaved with Rust compilation where the regression depends on external objects, archives, DLLs, or platform linkers. When the built binary is part of the signal, the harness executes it and treats process success/output as validation.

## Dependencies

- Run-make support helpers: `cc`, `extra_c_flags`, `extra_cxx_flags`, `run`, `rustc`, `static_lib_name`.
- Local same-test siblings include `nonclike.rs`, `test.c`.

## Integration Points

This is the integration driver for `return-non-c-like-enum`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
