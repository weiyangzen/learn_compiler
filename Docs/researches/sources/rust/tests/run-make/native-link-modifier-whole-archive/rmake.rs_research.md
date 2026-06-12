# Research: sources/rust/tests/run-make/native-link-modifier-whole-archive/rmake.rs

## Purpose

`sources/rust/tests/run-make/native-link-modifier-whole-archive/rmake.rs` is the run-make harness for the `native-link-modifier-whole-archive` case, a native-library linking modifier test for native link modifier whole archive. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ ignore-cross-compile`. It compiles or consumes local inputs `c_static_lib_with_constructor.cpp`, `directly_linked.rs`, `directly_linked_test_plus_whole_archive.rs`, `directly_linked_test_minus_whole_archive.rs`, `rlib_with_cmdline_native_lib.rs`, `indirectly_linked.rs`, `native_lib_in_src.rs`, `indirectly_linked_via_attr.rs`. It exercises crate-type selections `rlib`, `rlib`. Notable rustc/linker flags include `-EHs`, `-c`, `-lstatic:+whole-archive=c_static_lib_with_constructor`, `--test`, `-lstatic:+whole-archive=c_static_lib_with_constructor`, `--test`, `-lstatic:-whole-archive=c_static_lib_with_constructor`, `-lstatic:-bundle,+whole-archive=c_static_lib_with_constructor`. Harness calls observed: `rustc`, `run`, `assert_stdout_contains`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Run-make helper imports: `cxx`, `is_windows_msvc`, `llvm_ar`, `run`, `run_with_args`, `rustc`, `static_lib_name`.
- Harness APIs used in flow: `rustc`, `run`, `assert_stdout_contains`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation. Failure cases are explicit: `run_fail` and assertion helpers check exit codes, stderr/stdout fragments, or generated artifact sets.

## Dependencies

- Run-make support helpers: `cxx`, `is_windows_msvc`, `llvm_ar`, `run`, `run_with_args`, `rustc`, `static_lib_name`.
- Local same-test siblings include `c_static_lib_with_constructor.cpp`, `directly_linked.rs`, `directly_linked_test_minus_whole_archive.rs`, `directly_linked_test_plus_whole_archive.rs`, `indirectly_linked.rs`, `indirectly_linked_via_attr.rs`, `native_lib_in_src.rs`, `rlib_with_cmdline_native_lib.rs`.

## Integration Points

This is the integration driver for `native-link-modifier-whole-archive`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
- Stdout is part of the oracle for print/help/linker-output tests.
