# Research: sources/rust/tests/run-make/use-suggestions-rust-2018/rmake.rs

## Purpose
It drives `use-suggestions-rust-2018` with `rustc`, `run`, `ar`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 20 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `main`.
- Imports or extern crates visible in the file: `run_make_support::{rust_lib_name, rustc}`.

## Control Flow
- The harness issues helper commands in this file, notably `rustc`, `run`, `run_fail`.
- Command builders are configured through chained calls such as `input`, `run`, `edition`, `extern_`, `run_fail`, `assert_stderr_contains`.
- The scripted flow references listed local inputs: `ep-nested-lib.rs`, `use-suggestions.rs`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/use-suggestions-rust-2018/ep-nested-lib.rs`, `sources/rust/tests/run-make/use-suggestions-rust-2018/use-suggestions.rs`.
- Rust imports/extern crates: `run_make_support::{rust_lib_name, rustc}`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustc`.

## Integration Points
- This file is the orchestration point for `use-suggestions-rust-2018` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.
- It names listed sibling inputs including `ep-nested-lib.rs`, `use-suggestions.rs`.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.
- Target/platform conditionals or explicit target choices can make the test behave differently across builders.
- String-matching assertions may need updates when compiler or rustdoc messages change without semantic regressions.

## Test/Build Signals
- Build/test signals are the explicit command invocations `rustc`, `run`, `run_fail` and their configured expectations.
- The source contains `assert_stderr_contains`, indicating output, exit-status, failure-mode, or filecheck validation.
- The source contains `run_fail`, indicating output, exit-status, failure-mode, or filecheck validation.
- The source contains `run()`, indicating output, exit-status, failure-mode, or filecheck validation.
