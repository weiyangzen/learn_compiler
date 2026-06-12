# Research: sources/rust/tests/run-make/raw-dylib-inline-cross-dylib/rmake.rs

## Purpose

`sources/rust/tests/run-make/raw-dylib-inline-cross-dylib/rmake.rs` is the run-make harness for the `raw-dylib-inline-cross-dylib` case, a raw-dylib import/linking test for raw dylib inline cross dylib. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ only-windows`. It compiles or consumes local inputs `lib.rs`, `lib_wrapper.rs`, `driver.rs`, `driver.exe`, `extern_1.c`, `extern_2.c`, `extern_1.obj`, `extern_2.obj`, `extern_1.c`, `extern_2.c`; plus 2 more. It exercises crate-type selections `dylib`, `dylib`, `bin`. Notable rustc/linker flags include `-Cprefer-dynamic`, `-Cprefer-dynamic`, `-Cprefer-dynamic`, `--private-headers`, `-c`, `-c`, `-link`, `-dll`, `-out:extern_1.dll`, `-noimplib`, `-link`, `-dll`, `-out:extern_2.dll`, `-noimplib`; plus 6 more. Harness calls observed: `rustc`, `cc`, `run`, `assert_stdout_contains`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Run-make helper imports: `cc`, `diff`, `is_windows_msvc`, `llvm_objdump`, `run`, `rustc`.
- Harness APIs used in flow: `rustc`, `cc`, `run`, `assert_stdout_contains`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. Native compilation or direct linker commands are interleaved with Rust compilation where the regression depends on external objects, archives, DLLs, or platform linkers. When the built binary is part of the signal, the harness executes it and treats process success/output as validation. Failure cases are explicit: `run_fail` and assertion helpers check exit codes, stderr/stdout fragments, or generated artifact sets.

## Dependencies

- Run-make support helpers: `cc`, `diff`, `is_windows_msvc`, `llvm_objdump`, `run`, `rustc`.
- Local same-test siblings include `driver.rs`, `extern_1.c`, `extern_2.c`, `lib.rs`, `lib_wrapper.rs`, `output.txt`.

## Integration Points

This is the integration driver for `raw-dylib-inline-cross-dylib`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
- Stdout is part of the oracle for print/help/linker-output tests.
