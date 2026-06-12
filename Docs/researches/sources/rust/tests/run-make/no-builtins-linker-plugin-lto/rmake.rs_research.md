# Research: sources/rust/tests/run-make/no-builtins-linker-plugin-lto/rmake.rs

## Purpose

`sources/rust/tests/run-make/no-builtins-linker-plugin-lto/rmake.rs` is the run-make harness for the `no-builtins-linker-plugin-lto` case, a negative or edge-case compiler behavior test for no builtins linker plugin lto. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ only-x86_64-unknown-linux-gnu`. It compiles or consumes local inputs `no_builtins.rs`, `main.rs`. It exercises crate-type selections `rlib`. Notable rustc/linker flags include `-Csave-temps`, `-Clinker-features=-lld`, `t`. Harness calls observed: `rustc`, `run`, `run_fail`, `assert_stderr_contains`.

## Important APIs/Data Structures

- Crate-level attributes: `no_builtins`.
- Functions/entry points: `main`, `not_bitcode`.
- Run-make helper imports: `cwd`, `has_extension`, `llvm_ar`, `llvm_bcanalyzer`, `rust_lib_name`, `rustc`.
- Harness APIs used in flow: `rustc`, `run`, `run_fail`, `assert_stderr_contains`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation. Failure cases are explicit: `run_fail` and assertion helpers check exit codes, stderr/stdout fragments, or generated artifact sets.

## Dependencies

- Standard library modules are used where the source imports `std` APIs for memory casts, atomics, files, paths, environment, or process assertions.
- Run-make support helpers: `cwd`, `has_extension`, `llvm_ar`, `llvm_bcanalyzer`, `rust_lib_name`, `rustc`.
- Local same-test siblings include `main.rs`, `no_builtins.rs`.

## Integration Points

This is the integration driver for `no-builtins-linker-plugin-lto`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.
- Diagnostics are part of the contract; wording or classification changes can break the test even when compilation behavior is otherwise correct.

## Test/Build Signals

- Expected failures must fail through `run_fail`, often with checked exit codes or stderr fragments.
- Built binaries are expected to run successfully when `run(...)` is present.
- Compiler/linker diagnostics are validated through stderr assertions.
