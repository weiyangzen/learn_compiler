# Research: sources/rust/tests/run-make/remap-path-prefix-std/rmake.rs

## Purpose

`sources/rust/tests/run-make/remap-path-prefix-std/rmake.rs` is the run-make harness for the `remap-path-prefix-std` case, a path-remapping regression test for remap path prefix std. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ needs-std-remap-debuginfo`, `//@ only-linux`. It compiles or consumes local inputs `libstd.rlib`. Harness calls observed: `rustc`, `run`, `assert_stdout_contains`, `shallow_find_files`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Key macros: `assert!`.
- Run-make helper imports: `llvm_dwarfdump`, `rfs`, `rustc`, `shallow_find_files`, `source_root`.
- Harness APIs used in flow: `rustc`, `run`, `assert_stdout_contains`, `shallow_find_files`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation. Failure cases are explicit: `run_fail` and assertion helpers check exit codes, stderr/stdout fragments, or generated artifact sets.

## Dependencies

- Standard library modules are used where the source imports `std` APIs for memory casts, atomics, files, paths, environment, or process assertions.
- Run-make support helpers: `llvm_dwarfdump`, `rfs`, `rustc`, `shallow_find_files`, `source_root`.

## Integration Points

This is the integration driver for `remap-path-prefix-std`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
- Stdout is part of the oracle for print/help/linker-output tests.
- Generated artifact presence, absence, and naming are checked through filesystem probes.
