# Research: sources/rust/tests/run-make/optimization-remarks-dir-pgo/rmake.rs

## Purpose

`sources/rust/tests/run-make/optimization-remarks-dir-pgo/rmake.rs` is the run-make harness for the `optimization-remarks-dir-pgo` case, a profile/optimization artifact test for optimization remarks dir pgo. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ needs-profiler-runtime`, `//@ ignore-cross-compile`. It compiles or consumes local inputs `foo.rs`, `foo.rs`. Notable rustc/linker flags include `-Cremark=all`, `-Zremark-dir=profiles`. Harness calls observed: `rustc`, `run`, `llvm_profdata`, `shallow_find_files`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Key macros: `assert!`.
- Run-make helper imports: `has_extension`, `has_prefix`, `invalid_utf8_contains`, `llvm_profdata`, `run`, `rustc`, `shallow_find_files`.
- Harness APIs used in flow: `rustc`, `run`, `llvm_profdata`, `shallow_find_files`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation.

## Dependencies

- Run-make support helpers: `has_extension`, `has_prefix`, `invalid_utf8_contains`, `llvm_profdata`, `run`, `rustc`, `shallow_find_files`.
- Local same-test siblings include `foo.rs`.

## Integration Points

This is the integration driver for `optimization-remarks-dir-pgo`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.
- LTO/PGO flows are sensitive to LLVM version, profiler runtime availability, and generated file naming.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
- Generated artifact presence, absence, and naming are checked through filesystem probes.
- Profile data generation and merge must complete before the optimizing compile can be validated.
