# Research: sources/rust/tests/run-make/remap-path-prefix/rmake.rs

## Purpose

`sources/rust/tests/run-make/remap-path-prefix/rmake.rs` is the run-make harness for the `remap-path-prefix` case, a path-remapping regression test for remap path prefix. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ needs-target-std`. It compiles or consumes local inputs `auxiliary/lib.rs`, `auxiliary/lib.rs`, `auxiliary/lib.rs`, `auxiliary/lib.rs`, `auxiliary/lib.rs`, `auxiliary/lib.rs`. It exercises crate-type selections `lib`, `lib`, `lib`, `lib`, `lib`, `lib`. Notable rustc/linker flags include `--remap-path-scope=object`, `--remap-path-scope=macro`, `--remap-path-scope=documentation`, `-Zunstable-options`, `--remap-path-scope=diagnostics,object`, `--remap-path-scope=diagnostics,documentation,object`, `-Zunstable-options`, `-Csplit-debuginfo=off`, `-Csplit-debuginfo=off`, `-Csplit-debuginfo=off`, `-Csplit-debuginfo=off`, `-Csplit-debuginfo=off`. Harness calls observed: `rustc`, `run`.

## Important APIs/Data Structures

- Functions/entry points: `main`, `rmeta_contains`, `rmeta_not_contains`.
- Key macros: `println!`.
- Run-make helper imports: `bstr`, `is_darwin`, `rfs`, `rustc`.
- Harness APIs used in flow: `rustc`, `run`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation.

## Dependencies

- Run-make support helpers: `bstr`, `is_darwin`, `rfs`, `rustc`.

## Integration Points

This is the integration driver for `remap-path-prefix`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
