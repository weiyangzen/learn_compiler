# Research: sources/rust/tests/run-make/musl-default-linking/rmake.rs

## Purpose

`sources/rust/tests/run-make/musl-default-linking/rmake.rs` is the run-make harness for the `musl-default-linking` case, a run-make regression test for musl default linking. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ needs-llvm-components: aarch64 arm powerpc x86`. Notable rustc/linker flags include `-Zunstable-options`. Harness calls observed: `rustc`, `run`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Data/module items: structs none declared directly; enums none declared directly; statics `LEGACY_STATIC_LINKING_TARGETS`, `str`; modules none declared directly.
- Run-make helper imports: `rustc`, `serde_json`.
- Harness APIs used in flow: `rustc`, `run`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation.

## Dependencies

- Run-make support helpers: `rustc`, `serde_json`.

## Integration Points

This is the integration driver for `musl-default-linking`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
