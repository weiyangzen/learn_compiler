# Research: sources/rust/tests/run-make/rlib-format-packed-bundled-libs-3/rmake.rs

## Purpose
It drives `rlib-format-packed-bundled-libs-3` with `rustc`, `cc`, `run`, `ar`, `diff`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 84 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `main`.
- Imports or extern crates visible in the file: `run_make_support::{ build_native_static_lib, llvm_ar, regex, rfs, rust_lib_name, rustc, static_lib_name, }`.
- Macro invocations visible in the file include `assert!`.

## Control Flow
- The harness issues helper commands in this file, notably `rustc`, `run`, `static_lib_name`.
- Command builders are configured through chained calls such as `input`, `crate_type`, `run`, `extern_`, `cfg`, `arg`, `assert_stdout_contains`, `print`.
- The scripted flow references listed local inputs: `rust_dep_cfg.rs`, `main.rs`, `rust_dep.rs`, `native_dep_1.c`, `native_dep_2.c`, `native_dep_3.c`, `native_dep_4.c`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/rlib-format-packed-bundled-libs-3/rust_dep_cfg.rs`, `sources/rust/tests/run-make/rlib-format-packed-bundled-libs-3/main.rs`, `sources/rust/tests/run-make/rlib-format-packed-bundled-libs-3/rust_dep.rs`, `sources/rust/tests/run-make/rlib-format-packed-bundled-libs-3/native_dep_1.c`, `sources/rust/tests/run-make/rlib-format-packed-bundled-libs-3/native_dep_2.c`, `sources/rust/tests/run-make/rlib-format-packed-bundled-libs-3/native_dep_3.c`, `sources/rust/tests/run-make/rlib-format-packed-bundled-libs-3/native_dep_4.c`.
- Rust imports/extern crates: `run_make_support::{ build_native_static_lib, llvm_ar, regex, rfs, rust_lib_name, rustc, static_lib_name, }`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustc`.
- Tool dependency signaled in source text: `cc`.

## Integration Points
- This file is the orchestration point for `rlib-format-packed-bundled-libs-3` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.
- It names listed sibling inputs including `rust_dep_cfg.rs`, `main.rs`, `rust_dep.rs`, `native_dep_1.c`, `native_dep_2.c`, `native_dep_3.c`, `native_dep_4.c`.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.
- Target/platform conditionals or explicit target choices can make the test behave differently across builders.
- String-matching assertions may need updates when compiler or rustdoc messages change without semantic regressions.

## Test/Build Signals
- Build/test signals are the explicit command invocations `rustc`, `run`, `static_lib_name` and their configured expectations.
- The source contains `assert_stdout_contains`, indicating output, exit-status, failure-mode, or filecheck validation.
- The source contains `run()`, indicating output, exit-status, failure-mode, or filecheck validation.
