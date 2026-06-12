# Research: sources/rust/tests/run-make/non-pie-thread-local/rmake.rs

## Purpose

`sources/rust/tests/run-make/non-pie-thread-local/rmake.rs` is the run-make harness for the `non-pie-thread-local` case, a run-make regression test for non pie thread local. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ ignore-cross-compile`, `//@ only-linux`. It compiles or consumes local inputs `foo.rs`, `foo.c`, `foo.c`. Notable rustc/linker flags include `-lfoo`, `-Wl,--gc-sections`, `-lpthread`, `-ldl`, `-lfoo`, `-Wl,--gc-sections`, `-lpthread`, `-ldl`, `-pie`, `-fPIC`. Harness calls observed: `rustc`, `cc`, `run`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Key macros: `thread_local!`.
- Run-make helper imports: `cc`, `cwd`, `run`, `rustc`.
- Harness APIs used in flow: `rustc`, `cc`, `run`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. Native compilation or direct linker commands are interleaved with Rust compilation where the regression depends on external objects, archives, DLLs, or platform linkers. When the built binary is part of the signal, the harness executes it and treats process success/output as validation.

## Dependencies

- Run-make support helpers: `cc`, `cwd`, `run`, `rustc`.
- Local same-test siblings include `foo.c`, `foo.rs`.

## Integration Points

This is the integration driver for `non-pie-thread-local`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
