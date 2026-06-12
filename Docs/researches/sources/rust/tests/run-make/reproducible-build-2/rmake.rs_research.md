# Research: sources/rust/tests/run-make/reproducible-build-2/rmake.rs

## Purpose

`sources/rust/tests/run-make/reproducible-build-2/rmake.rs` is the run-make harness for the `reproducible-build-2` case, a reproducible-build metadata and linker-output test. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ ignore-cross-compile`, `//@ ignore-windows-gnu`. It compiles or consumes local inputs `reproducible-build-aux.rs`, `reproducible-build.rs`, `reproducible-build-aux.rs`, `reproducible-build.rs`, `reproducible-build.rs`. It exercises crate-type selections `rlib`, `rlib`. Notable rustc/linker flags include `-Clto=fat`, `-Clink-arg=/Brepro`, `--remap-path-prefix=/sysroot=/sysroot`. Harness calls observed: `rustc`, `run`, `rename`, `remove_file`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Key macros: `assert_eq!`.
- Run-make helper imports: `bin_name`, `is_windows_msvc`, `rfs`, `rust_lib_name`, `rustc`.
- Harness APIs used in flow: `rustc`, `run`, `rename`, `remove_file`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation.

## Dependencies

- Run-make support helpers: `bin_name`, `is_windows_msvc`, `rfs`, `rust_lib_name`, `rustc`.
- Local same-test siblings include `linker.rs`, `reproducible-build-aux.rs`, `reproducible-build.rs`.

## Integration Points

This is the integration driver for `reproducible-build-2`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.
- LTO/PGO flows are sensitive to LLVM version, profiler runtime availability, and generated file naming.
- Filesystem state is part of the scenario, so stale artifacts or path normalization changes can mask the intended regression.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
- Generated artifact presence, absence, and naming are checked through filesystem probes.
