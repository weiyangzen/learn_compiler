# Research: sources/rust/tests/run-make/pdb-alt-path/rmake.rs

## Purpose

`sources/rust/tests/run-make/pdb-alt-path/rmake.rs` is the run-make harness for the `pdb-alt-path` case, a run-make regression test for pdb alt path. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ only-x86_64-pc-windows-msvc`. It compiles or consumes local inputs `main.rs`, `main.rs`. It exercises crate-type selections `bin`, `bin`. Notable rustc/linker flags include `-g`, `-Cforce-frame-pointers`, `-g`, `-Cforce-frame-pointers`. Harness calls observed: `rustc`, `run`, `assert_stdout_contains`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Run-make helper imports: `bin_name`, `invalid_utf8_contains`, `invalid_utf8_not_contains`, `run`, `rustc`.
- Harness APIs used in flow: `rustc`, `run`, `assert_stdout_contains`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation. Failure cases are explicit: `run_fail` and assertion helpers check exit codes, stderr/stdout fragments, or generated artifact sets.

## Dependencies

- Run-make support helpers: `bin_name`, `invalid_utf8_contains`, `invalid_utf8_not_contains`, `run`, `rustc`.
- Local same-test siblings include `main.rs`.

## Integration Points

This is the integration driver for `pdb-alt-path`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- Platform specificity is high; linker names, stdout/stderr routing, and import-library behavior differ between MSVC, lld-link, and GNU-style tools.
- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
- Stdout is part of the oracle for print/help/linker-output tests.
