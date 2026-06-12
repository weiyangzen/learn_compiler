# Research: sources/rust/tests/run-make/repr128-dwarf/rmake.rs

## Purpose

`sources/rust/tests/run-make/repr128-dwarf/rmake.rs` is the run-make harness for the `repr128-dwarf` case, a run-make regression test for repr128 dwarf. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ ignore-cross-compile`, `//@ ignore-wasm (`object` can't handle wasm object files)`, `//@ ignore-windows`. It compiles or consumes local inputs `main.rs`. Notable rustc/linker flags include `-Cdebuginfo=2`. Harness calls observed: `rustc`, `run`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Key macros: `assert_eq!`.
- Run-make helper imports: `gimli`, `object`, `rfs`, `rustc`.
- Harness APIs used in flow: `rustc`, `run`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation.

## Dependencies

- Standard library modules are used where the source imports `std` APIs for memory casts, atomics, files, paths, environment, or process assertions.
- Run-make support helpers: `gimli`, `object`, `rfs`, `rustc`.
- Local same-test siblings include `main.rs`.

## Integration Points

This is the integration driver for `repr128-dwarf`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
