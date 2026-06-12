# Research: sources/rust/tests/run-make/rustc-help/rmake.rs

## Purpose
It drives `rustc-help` with `rustc`, `run`, `ar`, `diff`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 51 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `main`.
- Imports or extern crates visible in the file: `run_make_support::{bare_rustc, diff, similar}`.
- Macro invocations visible in the file include `format!`.

## Control Flow
- The harness issues helper commands in this file, notably `run`, `run_fail`, `diff`.
- Command builders are configured through chained calls such as `arg`, `run`, `args`, `run_fail`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Rust imports/extern crates: `run_make_support::{bare_rustc, diff, similar}`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustc`.

## Integration Points
- This file is the orchestration point for `rustc-help` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.

## Test/Build Signals
- Build/test signals are the explicit command invocations `run`, `run_fail`, `diff` and their configured expectations.
- The source contains `run_fail`, indicating output, exit-status, failure-mode, or filecheck validation.
- The source contains `run()`, indicating output, exit-status, failure-mode, or filecheck validation.
