# Research: sources/rust/tests/run-make/rustdoc-shared-flags/rmake.rs

## Purpose
It drives `rustdoc-shared-flags` with `rustc`, `rustdoc`, `run`, `ar`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 14 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `compare_outputs`, `main`.
- Imports or extern crates visible in the file: `run_make_support::{Diff, rustc, rustdoc}`.

## Control Flow
- The harness issues helper commands in this file, notably `rustc`, `rustdoc`, `run`.
- Command builders are configured through chained calls such as `args`, `run`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Rust imports/extern crates: `run_make_support::{Diff, rustc, rustdoc}`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustc`.
- Tool dependency signaled in source text: `rustdoc`.

## Integration Points
- This file is the orchestration point for `rustdoc-shared-flags` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.
- It participates in rustdoc output, doctest, JSON, scrape-examples, or dep-info validation.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.

## Test/Build Signals
- Build/test signals are the explicit command invocations `rustc`, `rustdoc`, `run` and their configured expectations.
- The source contains `run()`, indicating output, exit-status, failure-mode, or filecheck validation.
