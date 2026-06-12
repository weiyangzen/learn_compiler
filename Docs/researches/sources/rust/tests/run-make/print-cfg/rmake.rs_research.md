# Research: sources/rust/tests/run-make/print-cfg/rmake.rs

## Purpose

`sources/rust/tests/run-make/print-cfg/rmake.rs` is the run-make harness for the `print-cfg` case, a run-make regression test for print cfg. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ needs-llvm-components: arm x86`. Harness calls observed: `rustc`, `run`.

## Important APIs/Data Structures

- Functions/entry points: `main`, `check`, `check_`.
- Data/module items: structs `PrintCfg`; enums none declared directly; statics `str`, `str`, `str`; modules none declared directly.
- Key macros: `assert!`.
- Run-make helper imports: `rfs`, `rustc`.
- Harness APIs used in flow: `rustc`, `run`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation.

## Dependencies

- Standard library modules are used where the source imports `std` APIs for memory casts, atomics, files, paths, environment, or process assertions.
- Run-make support helpers: `rfs`, `rustc`.

## Integration Points

This is the integration driver for `print-cfg`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- Platform specificity is high; linker names, stdout/stderr routing, and import-library behavior differ between MSVC, lld-link, and GNU-style tools.
- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
