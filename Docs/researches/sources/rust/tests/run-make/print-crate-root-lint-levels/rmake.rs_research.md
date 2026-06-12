# Research: sources/rust/tests/run-make/print-crate-root-lint-levels/rmake.rs

## Purpose

`sources/rust/tests/run-make/print-crate-root-lint-levels/rmake.rs` is the run-make harness for the `print-crate-root-lint-levels` case, a run-make regression test for print crate root lint levels. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. It compiles or consumes local inputs `lib.rs`. Notable rustc/linker flags include `-Zunstable-options`. Harness calls observed: `rustc`, `run`.

## Important APIs/Data Structures

- External crate edges: `run_make_support`.
- Functions/entry points: `main`, `check`.
- Data/module items: structs `CrateRootLintLevels`, `Contains`; enums none declared directly; statics `str`, `str`, `str`; modules none declared directly.
- Key macros: `assert!`.
- Run-make helper imports: `rustc`.
- Harness APIs used in flow: `rustc`, `run`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation.

## Dependencies

- Rust crates: `run_make_support`.
- Standard library modules are used where the source imports `std` APIs for memory casts, atomics, files, paths, environment, or process assertions.
- Run-make support helpers: `rustc`.
- Local same-test siblings include `lib.rs`.

## Integration Points

This is the integration driver for `print-crate-root-lint-levels`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
