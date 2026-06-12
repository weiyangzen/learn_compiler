# Research: sources/rust/tests/run-make/reproducible-build/rmake.rs

## Purpose

`sources/rust/tests/run-make/reproducible-build/rmake.rs` is the run-make harness for the `reproducible-build` case, a reproducible-build metadata and linker-output test. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ ignore-cross-compile (linker binary needs to run)`. It compiles or consumes local inputs `reproducible-build-aux.rs`, `reproducible-build.rs`, `reproducible-build.rs`, `linker.rs`, `reproducible-build-aux.rs`, `reproducible-build.rs`, `reproducible-build.rs`, `reproducible-build-aux.rs`, `reproducible-build.rs`, `reproducible-build.rs`; plus 3 more. It exercises crate-type selections `rlib`, `rlib`, `rlib`, `rlib`, `bin`, `bin`, `rlib`, `rlib`. Notable rustc/linker flags include `-g`, `-g`, `--remap-path-prefix=/a=/c`, `--remap-path-prefix=/b=/c`, `-Cdebuginfo=2`, `-Cdebuginfo=2`, `-Zremap-cwd-prefix=`, `-Zremap-cwd-prefix=`, `-Zremap-cwd-prefix=.`, `-Zremap-cwd-prefix=.`. Harness calls observed: `rustc`, `run`, `run_in_tmpdir`, `create_dir`, `copy`, `rename`.

## Important APIs/Data Structures

- Functions/entry points: `main`, `smoke_test`, `paths_test`, `diff_dir_test`.
- Data/module items: structs `constructors`; enums `variant`, `SmokeFlag`, `PathsFlag`, `CrateType`, `RemapType`; statics none declared directly; modules none declared directly.
- Key macros: `println!`, `assert!`.
- Run-make helper imports: `bin_name`, `cwd`, `diff`, `is_darwin`, `is_windows`, `regex`, `rfs`, `run_in_tmpdir`, `rust_lib_name`, `rustc`.
- Harness APIs used in flow: `rustc`, `run`, `run_in_tmpdir`, `create_dir`, `copy`, `rename`.

## Control Flow

The harness partitions scenarios into temporary directories so each compilation/linking permutation sees a clean artifact set. It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation.

## Dependencies

- Standard library modules are used where the source imports `std` APIs for memory casts, atomics, files, paths, environment, or process assertions.
- Run-make support helpers: `bin_name`, `cwd`, `diff`, `is_darwin`, `is_windows`, `regex`, `rfs`, `run_in_tmpdir`, `rust_lib_name`, `rustc`.
- Local same-test siblings include `linker.rs`, `reproducible-build-aux.rs`, `reproducible-build.rs`.

## Integration Points

This is the integration driver for `reproducible-build`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.
- Filesystem state is part of the scenario, so stale artifacts or path normalization changes can mask the intended regression.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
