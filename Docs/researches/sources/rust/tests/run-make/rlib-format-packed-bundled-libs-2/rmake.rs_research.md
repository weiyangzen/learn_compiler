# Research: sources/rust/tests/run-make/rlib-format-packed-bundled-libs-2/rmake.rs

## Purpose
It drives `rlib-format-packed-bundled-libs-2` with `rustc`, `run`, `ar`, `nm`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 30 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `main`.
- Imports or extern crates visible in the file: `run_make_support::{llvm_ar, llvm_nm, rfs, rust_lib_name, rustc}`.

## Control Flow
- The harness issues helper commands in this file, notably `rustc`, `run`, `llvm_nm`.
- Command builders are configured through chained calls such as `input`, `crate_type`, `output`, `run`, `arg`, `assert_stdout_contains`, `extern_`.
- The scripted flow references listed local inputs: `rust_dep.rs`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/rlib-format-packed-bundled-libs-2/rust_dep.rs`.
- Rust imports/extern crates: `run_make_support::{llvm_ar, llvm_nm, rfs, rust_lib_name, rustc}`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustc`.

## Integration Points
- This file is the orchestration point for `rlib-format-packed-bundled-libs-2` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.
- It names listed sibling inputs including `rust_dep.rs`.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.
- String-matching assertions may need updates when compiler or rustdoc messages change without semantic regressions.

## Test/Build Signals
- Build/test signals are the explicit command invocations `rustc`, `run`, `llvm_nm` and their configured expectations.
- The source contains `assert_stdout_contains`, indicating output, exit-status, failure-mode, or filecheck validation.
- The source contains `run()`, indicating output, exit-status, failure-mode, or filecheck validation.
