# Research: sources/rust/tests/run-make/pgo-indirect-call-promotion/rmake.rs

## Purpose

`sources/rust/tests/run-make/pgo-indirect-call-promotion/rmake.rs` is the run-make harness for the `pgo-indirect-call-promotion` case, a profile/optimization artifact test for pgo indirect call promotion. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ needs-profiler-runtime`, `//@ ignore-cross-compile`. It compiles or consumes local inputs `opaque.rs`, `interesting.rs`, `main.rs`, `prof_data_dir`, `interesting.rs`. Harness calls observed: `rustc`, `run`, `llvm_profdata`, `create_dir`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Run-make helper imports: `llvm_filecheck`, `llvm_profdata`, `rfs`, `run`, `rustc`.
- Harness APIs used in flow: `rustc`, `run`, `llvm_profdata`, `create_dir`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation.

## Dependencies

- Run-make support helpers: `llvm_filecheck`, `llvm_profdata`, `rfs`, `run`, `rustc`.
- Local same-test siblings include `filecheck-patterns.txt`, `interesting.rs`, `main.rs`, `opaque.rs`.

## Integration Points

This is the integration driver for `pgo-indirect-call-promotion`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.
- LTO/PGO flows are sensitive to LLVM version, profiler runtime availability, and generated file naming.
- Filesystem state is part of the scenario, so stale artifacts or path normalization changes can mask the intended regression.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
- Profile data generation and merge must complete before the optimizing compile can be validated.
