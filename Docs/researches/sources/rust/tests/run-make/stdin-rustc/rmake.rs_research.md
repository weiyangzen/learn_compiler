# Research: sources/rust/tests/run-make/stdin-rustc/rmake.rs

## Purpose
It drives `stdin-rustc` with `rustc`, `run`, `ar`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 25 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `main`.
- Named types/constants/statics include `HELLO_WORLD`, `NOT_UTF8`.
- Imports or extern crates visible in the file: `std::path::PathBuf`, `run_make_support::{bin_name, rustc}`.
- Macro invocations visible in the file include `println!`, `world!`, `assert!`.

## Control Flow
- The harness issues helper commands in this file, notably `rustc`, `run`, `run_fail`, `bin_name`.
- Command builders are configured through chained calls such as `arg`, `stdin_buf`, `run`, `run_fail`, `assert_stderr_contains`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Rust imports/extern crates: `std::path::PathBuf`, `run_make_support::{bin_name, rustc}`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustc`.

## Integration Points
- This file is the orchestration point for `stdin-rustc` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.
- String-matching assertions may need updates when compiler or rustdoc messages change without semantic regressions.

## Test/Build Signals
- Build/test signals are the explicit command invocations `rustc`, `run`, `run_fail`, `bin_name` and their configured expectations.
- The source contains `assert_stderr_contains`, indicating output, exit-status, failure-mode, or filecheck validation.
- The source contains `run_fail`, indicating output, exit-status, failure-mode, or filecheck validation.
- The source contains `run()`, indicating output, exit-status, failure-mode, or filecheck validation.
