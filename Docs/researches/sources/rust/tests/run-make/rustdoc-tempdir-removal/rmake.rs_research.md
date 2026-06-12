# Research: sources/rust/tests/run-make/rustdoc-tempdir-removal/rmake.rs

## Purpose
It drives `rustdoc-tempdir-removal` with `rustdoc`, `run`, `ar`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 42 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `run_doctest_and_check_tmpdir`, `run_doctest_and_check_tmpdir_for_edition`, `main`.
- Imports or extern crates visible in the file: `std::path::Path`, `run_make_support::{path, rfs, rustdoc}`.
- Macro invocations visible in the file include `cfg!`, `panic!`.

## Control Flow
- The harness issues helper commands in this file, notably `rustdoc`, `run_fail`.
- Command builders are configured through chained calls such as `input`, `arg`, `edition`, `env`, `run_fail`, `assert_exit_code`, `assert_stdout_contains`.
- The scripted flow references listed local inputs: `compile-error.rs`, `run-error.rs`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/rustdoc-tempdir-removal/compile-error.rs`, `sources/rust/tests/run-make/rustdoc-tempdir-removal/run-error.rs`.
- Rust imports/extern crates: `std::path::Path`, `run_make_support::{path, rfs, rustdoc}`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustdoc`.

## Integration Points
- This file is the orchestration point for `rustdoc-tempdir-removal` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.
- It names listed sibling inputs including `compile-error.rs`, `run-error.rs`.
- It participates in rustdoc output, doctest, JSON, scrape-examples, or dep-info validation.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.
- Target/platform conditionals or explicit target choices can make the test behave differently across builders.
- String-matching assertions may need updates when compiler or rustdoc messages change without semantic regressions.

## Test/Build Signals
- Build/test signals are the explicit command invocations `rustdoc`, `run_fail` and their configured expectations.
- The source contains `assert_stdout_contains`, indicating output, exit-status, failure-mode, or filecheck validation.
- The source contains `assert_exit_code`, indicating output, exit-status, failure-mode, or filecheck validation.
- The source contains `run_fail`, indicating output, exit-status, failure-mode, or filecheck validation.
