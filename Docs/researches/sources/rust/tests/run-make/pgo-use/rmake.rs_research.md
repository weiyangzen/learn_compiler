# Research: sources/rust/tests/run-make/pgo-use/rmake.rs

## Purpose

`sources/rust/tests/run-make/pgo-use/rmake.rs` is the run-make harness for the `pgo-use` case, a profile/optimization artifact test for pgo use. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ needs-profiler-runtime`, `//@ ignore-cross-compile`. It compiles or consumes local inputs `main.rs`, `main.rs`. Notable rustc/linker flags include `-Cllvm-args=-disable-preinline`, `-Cllvm-args=-disable-preinline`. Harness calls observed: `rustc`, `run`, `llvm_profdata`, `shallow_find_files`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Run-make helper imports: `cwd`, `has_extension`, `has_prefix`, `llvm_filecheck`, `llvm_profdata`, `rfs`, `run_with_args`, `rustc`, `shallow_find_files`.
- Harness APIs used in flow: `rustc`, `run`, `llvm_profdata`, `shallow_find_files`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation.

## Dependencies

- Run-make support helpers: `cwd`, `has_extension`, `has_prefix`, `llvm_filecheck`, `llvm_profdata`, `rfs`, `run_with_args`, `rustc`, `shallow_find_files`.
- Local same-test siblings include `filecheck-patterns.txt`, `main.rs`.

## Integration Points

This is the integration driver for `pgo-use`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.
- LTO/PGO flows are sensitive to LLVM version, profiler runtime availability, and generated file naming.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
- Generated artifact presence, absence, and naming are checked through filesystem probes.
- Profile data generation and merge must complete before the optimizing compile can be validated.
