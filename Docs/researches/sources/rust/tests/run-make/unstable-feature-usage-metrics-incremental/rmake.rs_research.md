# Research: sources/rust/tests/run-make/unstable-feature-usage-metrics-incremental/rmake.rs

## Purpose
It drives `unstable-feature-usage-metrics-incremental` with `rustc`, `run`, `ar`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 92 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `find_feature_usage_metrics`, `main`, `test_metrics_dump`, `test_metrics_errors`.
- Imports or extern crates visible in the file: `std::path::{Path, PathBuf}`, `run_make_support::rfs::create_dir_all`, `run_make_support::{ cwd, filename_contains, has_extension, rfs, run_in_tmpdir, rustc, serde_json, shallow_find_files, }`.
- Compiler/test-facing attributes include `track_caller`.
- Macro invocations visible in the file include `dbg!`, `format!`, `assert!`, `json!`, `assert_eq!`.

## Control Flow
- The harness issues helper commands in this file, notably `rustc`, `run`, `run_fail`.
- Command builders are configured through chained calls such as `input`, `env`, `arg`, `run`, `run_fail`, `assert_stderr_contains`.
- The scripted flow references listed local inputs: `main.rs`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/unstable-feature-usage-metrics-incremental/main.rs`.
- Rust imports/extern crates: `std::path::{Path, PathBuf}`, `run_make_support::rfs::create_dir_all`, `run_make_support::{ cwd, filename_contains, has_extension, rfs, run_in_tmpdir, rustc, serde_json, shallow_find_files, }`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustc`.
- Compiler behavior is influenced by attributes such as `track_caller`.

## Integration Points
- This file is the orchestration point for `unstable-feature-usage-metrics-incremental` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.
- It names listed sibling inputs including `main.rs`.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.
- Target/platform conditionals or explicit target choices can make the test behave differently across builders.
- String-matching assertions may need updates when compiler or rustdoc messages change without semantic regressions.

## Test/Build Signals
- Build/test signals are the explicit command invocations `rustc`, `run`, `run_fail` and their configured expectations.
- The source contains `assert_stderr_contains`, indicating output, exit-status, failure-mode, or filecheck validation.
- The source contains `run_fail`, indicating output, exit-status, failure-mode, or filecheck validation.
- The source contains `run()`, indicating output, exit-status, failure-mode, or filecheck validation.
