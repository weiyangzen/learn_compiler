# Research: sources/rust/tests/run-make/remap-path-prefix-dwarf/rmake.rs

## Purpose

`sources/rust/tests/run-make/remap-path-prefix-dwarf/rmake.rs` is the run-make harness for the `remap-path-prefix-dwarf` case, a path-remapping regression test for remap path prefix dwarf. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ needs-target-std`, `//@ ignore-windows`. It compiles or consumes local inputs `src/quux.rs`. Notable rustc/linker flags include `-Cdebuginfo=2`, `--remap-path-prefix`, `-Csplit-debuginfo=off`, `-Cdebuginfo=2`, `--remap-path-prefix`, `-Csplit-debuginfo=off`, `-Cdebuginfo=2`, `--remap-path-scope=object`, `--remap-path-scope=diagnostics`, `-Csplit-debuginfo=off`, `--remap-path-prefix`, `--remap-path-prefix`, `--remap-path-prefix`. Harness calls observed: `rustc`, `run`, `assert_stdout_contains`.

## Important APIs/Data Structures

- Functions/entry points: `main`, `check_dwarf_deps`, `check_dwarf`.
- Data/module items: structs `DwarfTest`; enums `PathType`, `ScopeType`, `DwarfDump`, `PrefixType`; statics `str`; modules none declared directly.
- Run-make helper imports: `cwd`, `is_darwin`, `llvm_dwarfdump`, `rust_lib_name`, `rustc`.
- Harness APIs used in flow: `rustc`, `run`, `assert_stdout_contains`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation. Failure cases are explicit: `run_fail` and assertion helpers check exit codes, stderr/stdout fragments, or generated artifact sets.

## Dependencies

- Run-make support helpers: `cwd`, `is_darwin`, `llvm_dwarfdump`, `rust_lib_name`, `rustc`.

## Integration Points

This is the integration driver for `remap-path-prefix-dwarf`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
- Stdout is part of the oracle for print/help/linker-output tests.
