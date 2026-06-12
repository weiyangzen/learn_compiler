# Research: sources/rust/tests/run-make/pgo-gen-lto/rmake.rs

## Purpose

`sources/rust/tests/run-make/pgo-gen-lto/rmake.rs` is the run-make harness for the `pgo-gen-lto` case, a profile/optimization artifact test for pgo gen lto. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ needs-profiler-runtime`, `//@ ignore-cross-compile`. It compiles or consumes local inputs `test.rs`. Notable rustc/linker flags include `-Clto=fat`. Harness calls observed: `rustc`, `run`, `shallow_find_files`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Key macros: `assert_eq!`.
- Run-make helper imports: `cwd`, `has_extension`, `has_prefix`, `run`, `rustc`, `shallow_find_files`.
- Harness APIs used in flow: `rustc`, `run`, `shallow_find_files`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation.

## Dependencies

- Run-make support helpers: `cwd`, `has_extension`, `has_prefix`, `run`, `rustc`, `shallow_find_files`.
- Local same-test siblings include `test.rs`.

## Integration Points

This is the integration driver for `pgo-gen-lto`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.
- LTO/PGO flows are sensitive to LLVM version, profiler runtime availability, and generated file naming.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
- Generated artifact presence, absence, and naming are checked through filesystem probes.
