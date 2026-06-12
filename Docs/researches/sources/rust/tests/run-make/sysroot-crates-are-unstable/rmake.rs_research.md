# Research: sources/rust/tests/run-make/sysroot-crates-are-unstable/rmake.rs

## Purpose
It drives `sysroot-crates-are-unstable` with `rustc`, `run`, `ar`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 105 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `is_stable_crate`, `main`, `check_crate_is_unstable`, `get_unstable_sysroot_crates`, `get_all_crates_in_dir`, `crate_name_from_path`.
- Named types/constants/statics include `Crate`.
- Imports or extern crates visible in the file: `std::path::{Path, PathBuf}`, `std::str`, `run_make_support::{rfs, rustc, target}`.
- Compiler/test-facing attributes include `derive(Debug)`.
- Macro invocations visible in the file include `matches!`, `println!`, `print!`, `format!`, `assert!`, `vec!`.

## Control Flow
- The harness issues helper commands in this file, notably `rustc`, `run`, `run_fail`.
- Command builders are configured through chained calls such as `crate_type`, `extern_`, `input`, `stdin_buf`, `run_fail`, `assert_stderr_contains`, `print`, `target`, `run`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Rust imports/extern crates: `std::path::{Path, PathBuf}`, `std::str`, `run_make_support::{rfs, rustc, target}`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustc`.
- Compiler behavior is influenced by attributes such as `derive(Debug)`.

## Integration Points
- This file is the orchestration point for `sysroot-crates-are-unstable` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.
- Target/platform conditionals or explicit target choices can make the test behave differently across builders.
- String-matching assertions may need updates when compiler or rustdoc messages change without semantic regressions.

## Test/Build Signals
- Build/test signals are the explicit command invocations `rustc`, `run`, `run_fail` and their configured expectations.
- The source contains `assert_stderr_contains`, indicating output, exit-status, failure-mode, or filecheck validation.
- The source contains `run_fail`, indicating output, exit-status, failure-mode, or filecheck validation.
- The source contains `run()`, indicating output, exit-status, failure-mode, or filecheck validation.
