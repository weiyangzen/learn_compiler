# Research: sources/rust/tests/run-make/pdb-sobjname/rmake.rs

## Purpose

`sources/rust/tests/run-make/pdb-sobjname/rmake.rs` is the run-make harness for the `pdb-sobjname` case, a run-make regression test for pdb sobjname. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ only-windows-msvc`. It compiles or consumes local inputs `main.rs`, `my_great_crate_name.pdb`. It exercises crate-type selections `bin`. Notable rustc/linker flags include `-g`, `dump`, `-symbols`. Harness calls observed: `rustc`, `run`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Run-make helper imports: `llvm`, `rustc`.
- Harness APIs used in flow: `rustc`, `run`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation.

## Dependencies

- Run-make support helpers: `llvm`, `rustc`.
- Local same-test siblings include `main.rs`.

## Integration Points

This is the integration driver for `pdb-sobjname`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- Platform specificity is high; linker names, stdout/stderr routing, and import-library behavior differ between MSVC, lld-link, and GNU-style tools.
- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
