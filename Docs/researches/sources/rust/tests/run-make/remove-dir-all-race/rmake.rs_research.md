# Research: sources/rust/tests/run-make/remove-dir-all-race/rmake.rs

## Purpose

`sources/rust/tests/run-make/remove-dir-all-race/rmake.rs` is the run-make harness for the `remove-dir-all-race` case, a run-make regression test for remove dir all race. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ ignore-windows`. Harness calls observed: `run_in_tmpdir`, `create_dir`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Key macros: `println!`, `assert_eq!`, `assert!`.
- Run-make helper imports: `run_in_tmpdir`.
- Harness APIs used in flow: `run_in_tmpdir`, `create_dir`.

## Control Flow

The harness partitions scenarios into temporary directories so each compilation/linking permutation sees a clean artifact set.

## Dependencies

- Standard library modules are used where the source imports `std` APIs for memory casts, atomics, files, paths, environment, or process assertions.
- Run-make support helpers: `run_in_tmpdir`.

## Integration Points

This is the integration driver for `remove-dir-all-race`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- Filesystem state is part of the scenario, so stale artifacts or path normalization changes can mask the intended regression.

## Test/Build Signals

- A successful harness run is the primary build signal.
