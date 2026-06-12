# Research: sources/rust/tests/run-make/unstable-flag-required/rmake.rs

## Purpose
It drives `unstable-flag-required` with `rustdoc`, `run`, `diff`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 12 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `main`.
- Imports or extern crates visible in the file: `run_make_support::{diff, rustdoc}`.

## Control Flow
- The harness issues helper commands in this file, notably `rustdoc`, `run`, `run_fail`, `diff`.
- Command builders are configured through chained calls such as `input`, `run_fail`, `run`.
- The scripted flow references listed local inputs: `x.rs`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/unstable-flag-required/x.rs`.
- Rust imports/extern crates: `run_make_support::{diff, rustdoc}`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustdoc`.

## Integration Points
- This file is the orchestration point for `unstable-flag-required` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.
- It names listed sibling inputs including `x.rs`.
- It participates in rustdoc output, doctest, JSON, scrape-examples, or dep-info validation.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.

## Test/Build Signals
- Build/test signals are the explicit command invocations `rustdoc`, `run`, `run_fail`, `diff` and their configured expectations.
- The source contains `run_fail`, indicating output, exit-status, failure-mode, or filecheck validation.
- The source contains `run()`, indicating output, exit-status, failure-mode, or filecheck validation.
