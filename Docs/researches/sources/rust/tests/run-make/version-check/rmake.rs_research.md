# Research: sources/rust/tests/run-make/version-check/rmake.rs

## Purpose
It drives `version-check` with `rustc`, `run`, `ar`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 13 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `main`.
- Imports or extern crates visible in the file: `run_make_support::bare_rustc`.
- Macro invocations visible in the file include `assert_eq!`.

## Control Flow
- The harness issues helper commands in this file, notably `run`.
- Command builders are configured through chained calls such as `env`, `arg`, `run`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Rust imports/extern crates: `run_make_support::bare_rustc`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustc`.

## Integration Points
- This file is the orchestration point for `version-check` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.

## Test/Build Signals
- Build/test signals are the explicit command invocations `run` and their configured expectations.
- The source contains `run()`, indicating output, exit-status, failure-mode, or filecheck validation.
