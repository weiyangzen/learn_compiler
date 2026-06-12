# Research: sources/rust/tests/run-make/mixing-formats/rmake.rs

## Purpose

`sources/rust/tests/run-make/mixing-formats/rmake.rs` is the run-make harness for the `mixing-formats` case, a linkage-format compatibility test for mixing formats. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ ignore-cross-compile`. It compiles or consumes local inputs `foo.rs`, `bar1.rs`, `baz.rs`, `baz.rs`, `foo.rs`, `bar1.rs`, `baz.rs`, `baz.rs`, `foo.rs`, `bar1.rs`; plus 38 more. It exercises crate-type selections `rlib`, `dylib`, `dylib,rlib`, `bin`, `dylib`, `rlib`, `dylib,rlib`, `bin`, `rlib`, `dylib`; plus 38 more. Notable rustc/linker flags include `-Cprefer-dynamic`, `-Cprefer-dynamic`, `-Cprefer-dynamic`, `-Cprefer-dynamic`, `-Cprefer-dynamic`, `-Cprefer-dynamic`, `-Cprefer-dynamic`, `-Cprefer-dynamic`, `-Cprefer-dynamic`, `-Cprefer-dynamic`, `-Cprefer-dynamic`, `-Cprefer-dynamic`, `-Cprefer-dynamic`, `-Cprefer-dynamic`; plus 5 more. Harness calls observed: `rustc`, `run`, `run_in_tmpdir`, `run_fail`, `assert_exit_code`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Run-make helper imports: `run_in_tmpdir`, `rustc`.
- Harness APIs used in flow: `rustc`, `run`, `run_in_tmpdir`, `run_fail`, `assert_exit_code`.

## Control Flow

The harness partitions scenarios into temporary directories so each compilation/linking permutation sees a clean artifact set. It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation. Failure cases are explicit: `run_fail` and assertion helpers check exit codes, stderr/stdout fragments, or generated artifact sets.

## Dependencies

- Run-make support helpers: `run_in_tmpdir`, `rustc`.
- Local same-test siblings include `bar1.rs`, `bar2.rs`, `baz.rs`, `baz2.rs`, `foo.rs`.

## Integration Points

This is the integration driver for `mixing-formats`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.
- Diagnostics are part of the contract; wording or classification changes can break the test even when compilation behavior is otherwise correct.

## Test/Build Signals

- Expected failures must fail through `run_fail`, often with checked exit codes or stderr fragments.
- Built binaries are expected to run successfully when `run(...)` is present.
