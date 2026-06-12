# Research: sources/rust/tests/run-make/pretty-print-with-dep-file/rmake.rs

## Purpose

`sources/rust/tests/run-make/pretty-print-with-dep-file/rmake.rs` is the run-make harness for the `pretty-print-with-dep-file` case, a run-make regression test for pretty print with dep file. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ needs-target-std`. It compiles or consumes local inputs `with-dep.rs`, `with-dep.rs`. Notable rustc/linker flags include `-Zunpretty=expanded`, `-Zunpretty=normal`. Harness calls observed: `rustc`, `run`, `remove_file`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Key macros: `assert!`.
- Run-make helper imports: `invalid_utf8_contains`, `path`, `rfs`, `rustc`.
- Harness APIs used in flow: `rustc`, `run`, `remove_file`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation.

## Dependencies

- Run-make support helpers: `invalid_utf8_contains`, `path`, `rfs`, `rustc`.
- Local same-test siblings include `with-dep.rs`.

## Integration Points

This is the integration driver for `pretty-print-with-dep-file`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.
- Filesystem state is part of the scenario, so stale artifacts or path normalization changes can mask the intended regression.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
- Generated artifact presence, absence, and naming are checked through filesystem probes.
