# Research: sources/rust/tests/run-make/rustdoc-map-file/rmake.rs

## Purpose
It drives `rustdoc-map-file` with `rustdoc`, `run`, `ar`, `diff`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 54 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `main`.
- Imports or extern crates visible in the file: `run_make_support::rfs::read_to_string`, `run_make_support::{path, rustdoc, serde_json}`.
- Macro invocations visible in the file include `format!`, `eprintln!`, `panic!`.

## Control Flow
- The harness issues helper commands in this file, notably `rustdoc`, `run`.
- Command builders are configured through chained calls such as `input`, `crate_name`, `arg`, `out_dir`, `run`.
- The scripted flow references listed local inputs: `foo.rs`, `expected.json`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/rustdoc-map-file/foo.rs`, `sources/rust/tests/run-make/rustdoc-map-file/expected.json`.
- Rust imports/extern crates: `run_make_support::rfs::read_to_string`, `run_make_support::{path, rustdoc, serde_json}`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustdoc`.

## Integration Points
- This file is the orchestration point for `rustdoc-map-file` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.
- It names listed sibling inputs including `foo.rs`, `expected.json`.
- It participates in rustdoc output, doctest, JSON, scrape-examples, or dep-info validation.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.
- Target/platform conditionals or explicit target choices can make the test behave differently across builders.
- String-matching assertions may need updates when compiler or rustdoc messages change without semantic regressions.

## Test/Build Signals
- Build/test signals are the explicit command invocations `rustdoc`, `run` and their configured expectations.
- The source contains `run()`, indicating output, exit-status, failure-mode, or filecheck validation.
