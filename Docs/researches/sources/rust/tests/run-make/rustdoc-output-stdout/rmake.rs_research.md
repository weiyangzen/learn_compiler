# Research: sources/rust/tests/run-make/rustdoc-output-stdout/rmake.rs

## Purpose
It drives `rustdoc-output-stdout` with `rustdoc`, `run`, `ar`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 36 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `main`.
- Imports or extern crates visible in the file: `run_make_support::path_helpers::{cwd, has_extension, read_dir_entries_recursive}`, `run_make_support::{rustdoc, serde_json}`.
- Macro invocations visible in the file include `assert!`, `panic!`.

## Control Flow
- The harness issues helper commands in this file, notably `rustdoc`, `run`.
- Command builders are configured through chained calls such as `input`, `out_dir`, `arg`, `run`.
- The scripted flow references listed local inputs: `foo.rs`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/rustdoc-output-stdout/foo.rs`.
- Rust imports/extern crates: `run_make_support::path_helpers::{cwd, has_extension, read_dir_entries_recursive}`, `run_make_support::{rustdoc, serde_json}`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustdoc`.

## Integration Points
- This file is the orchestration point for `rustdoc-output-stdout` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.
- It names listed sibling inputs including `foo.rs`.
- It participates in rustdoc output, doctest, JSON, scrape-examples, or dep-info validation.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.
- Target/platform conditionals or explicit target choices can make the test behave differently across builders.

## Test/Build Signals
- Build/test signals are the explicit command invocations `rustdoc`, `run` and their configured expectations.
- The source contains `run()`, indicating output, exit-status, failure-mode, or filecheck validation.
