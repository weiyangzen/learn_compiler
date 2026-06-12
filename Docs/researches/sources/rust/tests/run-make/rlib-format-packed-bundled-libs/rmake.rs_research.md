# Research: sources/rust/tests/run-make/rlib-format-packed-bundled-libs/rmake.rs

## Purpose
It drives `rlib-format-packed-bundled-libs` with `rustc`, `run`, `ar`, `nm`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 84 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `main`.
- Imports or extern crates visible in the file: `run_make_support::{ bin_name, build_native_static_lib, cwd, filename_contains, is_windows_msvc, llvm_ar, llvm_nm, rfs, rust_lib_name, rustc, shallow_find_files, }`.

## Control Flow
- The harness issues helper commands in this file, notably `rustc`, `run`, `llvm_nm`, `bin_name`.
- Command builders are configured through chained calls such as `input`, `crate_type`, `arg`, `run`, `assert_stdout_contains`, `extern_`, `output`, `print`.
- The scripted flow references listed local inputs: `rust_dep_up.rs`, `main.rs`, `rust_dep_local.rs`, `native_dep_1.c`, `native_dep_2.c`, `native_dep_3.c`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/rlib-format-packed-bundled-libs/rust_dep_up.rs`, `sources/rust/tests/run-make/rlib-format-packed-bundled-libs/main.rs`, `sources/rust/tests/run-make/rlib-format-packed-bundled-libs/rust_dep_local.rs`, `sources/rust/tests/run-make/rlib-format-packed-bundled-libs/native_dep_1.c`, `sources/rust/tests/run-make/rlib-format-packed-bundled-libs/native_dep_2.c`, `sources/rust/tests/run-make/rlib-format-packed-bundled-libs/native_dep_3.c`.
- Rust imports/extern crates: `run_make_support::{ bin_name, build_native_static_lib, cwd, filename_contains, is_windows_msvc, llvm_ar, llvm_nm, rfs, rust_lib_name, rustc, shallow_find_files, }`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustc`.

## Integration Points
- This file is the orchestration point for `rlib-format-packed-bundled-libs` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.
- It names listed sibling inputs including `rust_dep_up.rs`, `main.rs`, `rust_dep_local.rs`, `native_dep_1.c`, `native_dep_2.c`, `native_dep_3.c`.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.
- Target/platform conditionals or explicit target choices can make the test behave differently across builders.
- String-matching assertions may need updates when compiler or rustdoc messages change without semantic regressions.

## Test/Build Signals
- Build/test signals are the explicit command invocations `rustc`, `run`, `llvm_nm`, `bin_name` and their configured expectations.
- The source contains `assert_stdout_contains`, indicating output, exit-status, failure-mode, or filecheck validation.
- The source contains `run()`, indicating output, exit-status, failure-mode, or filecheck validation.
