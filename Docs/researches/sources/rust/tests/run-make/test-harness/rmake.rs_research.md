# Research: sources/rust/tests/run-make/test-harness/rmake.rs

## Purpose
It drives `test-harness` with `rustc`, `cc`, `run`, `ar`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 25 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `main`.
- Imports or extern crates visible in the file: `run_make_support::{run, run_with_args, rustc}`.
- Compiler/test-facing attributes include `cfg_attr(..., ignore)`.
- Macro invocations visible in the file include `assert_eq!`.

## Control Flow
- The harness issues helper commands in this file, notably `rustc`, `run`.
- Command builders are configured through chained calls such as `arg`, `input`, `cfg`, `run`, `assert_stdout_contains`.
- The scripted flow references listed local inputs: `test-ignore-cfg.rs`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/test-harness/test-ignore-cfg.rs`.
- Rust imports/extern crates: `run_make_support::{run, run_with_args, rustc}`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustc`.
- Tool dependency signaled in source text: `cc`.
- Compiler behavior is influenced by attributes such as `cfg_attr(..., ignore)`.

## Integration Points
- This file is the orchestration point for `test-harness` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.
- It names listed sibling inputs including `test-ignore-cfg.rs`.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.
- String-matching assertions may need updates when compiler or rustdoc messages change without semantic regressions.

## Test/Build Signals
- Build/test signals are the explicit command invocations `rustc`, `run` and their configured expectations.
- The source contains `assert_stdout_contains`, indicating output, exit-status, failure-mode, or filecheck validation.
- The source contains `run()`, indicating output, exit-status, failure-mode, or filecheck validation.
