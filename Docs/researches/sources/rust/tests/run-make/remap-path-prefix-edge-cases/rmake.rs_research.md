# Research: sources/rust/tests/run-make/remap-path-prefix-edge-cases/rmake.rs

## Purpose

`sources/rust/tests/run-make/remap-path-prefix-edge-cases/rmake.rs` is the run-make harness for the `remap-path-prefix-edge-cases` case, a path-remapping regression test for remap path prefix edge cases. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ ignore-windows (does not support directories with = sign)`. Notable rustc/linker flags include `-Zunstable-options`. Harness calls observed: `rustc`, `cmd`, `run_in_tmpdir`, `run_fail`.

## Important APIs/Data Structures

- Functions/entry points: `main`, `broken_func`, `run_test`.
- Run-make helper imports: `CompletedProcess`, `assert_contains`, `assert_not_contains`, `cwd`, `rfs`, `run_in_tmpdir`, `rustc`, `rustdoc`.
- Harness APIs used in flow: `rustc`, `cmd`, `run_in_tmpdir`, `run_fail`.

## Control Flow

The harness partitions scenarios into temporary directories so each compilation/linking permutation sees a clean artifact set. It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. Native compilation or direct linker commands are interleaved with Rust compilation where the regression depends on external objects, archives, DLLs, or platform linkers. Failure cases are explicit: `run_fail` and assertion helpers check exit codes, stderr/stdout fragments, or generated artifact sets.

## Dependencies

- Standard library modules are used where the source imports `std` APIs for memory casts, atomics, files, paths, environment, or process assertions.
- Run-make support helpers: `CompletedProcess`, `assert_contains`, `assert_not_contains`, `cwd`, `rfs`, `run_in_tmpdir`, `rustc`, `rustdoc`.

## Integration Points

This is the integration driver for `remap-path-prefix-edge-cases`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- Diagnostics are part of the contract; wording or classification changes can break the test even when compilation behavior is otherwise correct.
- Filesystem state is part of the scenario, so stale artifacts or path normalization changes can mask the intended regression.

## Test/Build Signals

- Expected failures must fail through `run_fail`, often with checked exit codes or stderr fragments.
