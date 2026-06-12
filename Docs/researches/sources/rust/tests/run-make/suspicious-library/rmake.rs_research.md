# Research: sources/rust/tests/run-make/suspicious-library/rmake.rs

## Purpose
It drives `suspicious-library` with `rustc`, `cc`, `run`, `ar`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 15 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `main`.
- Imports or extern crates visible in the file: `std::fs::File`, `run_make_support::{dynamic_lib_name, rustc}`.

## Control Flow
- The harness issues helper commands in this file, notably `rustc`, `run`, `dynamic_lib_name`.
- Command builders are configured through chained calls such as `input`, `arg`, `run`.
- The scripted flow references listed local inputs: `foo.rs`, `bar.rs`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/suspicious-library/foo.rs`, `sources/rust/tests/run-make/suspicious-library/bar.rs`.
- Rust imports/extern crates: `std::fs::File`, `run_make_support::{dynamic_lib_name, rustc}`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustc`.
- Tool dependency signaled in source text: `cc`.

## Integration Points
- This file is the orchestration point for `suspicious-library` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.
- It names listed sibling inputs including `foo.rs`, `bar.rs`.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.

## Test/Build Signals
- Build/test signals are the explicit command invocations `rustc`, `run`, `dynamic_lib_name` and their configured expectations.
- The source contains `run()`, indicating output, exit-status, failure-mode, or filecheck validation.
