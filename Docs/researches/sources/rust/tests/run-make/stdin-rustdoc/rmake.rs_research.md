# Research: sources/rust/tests/run-make/stdin-rustdoc/rmake.rs

## Purpose
It drives `stdin-rustdoc` with `rustdoc`, `run`, `ar`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 28 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `main`.
- Named types/constants/statics include `INPUT`, `F`.
- Imports or extern crates visible in the file: `std::path::PathBuf`, `run_make_support::rustdoc`.
- Macro invocations visible in the file include `dbg!`, `assert!`.

## Control Flow
- The harness issues helper commands in this file, notably `rustdoc`, `run`, `run_fail`.
- Command builders are configured through chained calls such as `arg`, `out_dir`, `stdin_buf`, `run`, `run_fail`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Rust imports/extern crates: `std::path::PathBuf`, `run_make_support::rustdoc`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustdoc`.

## Integration Points
- This file is the orchestration point for `stdin-rustdoc` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.
- It participates in rustdoc output, doctest, JSON, scrape-examples, or dep-info validation.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.

## Test/Build Signals
- Build/test signals are the explicit command invocations `rustdoc`, `run`, `run_fail` and their configured expectations.
- The source contains `run_fail`, indicating output, exit-status, failure-mode, or filecheck validation.
- The source contains `run()`, indicating output, exit-status, failure-mode, or filecheck validation.
