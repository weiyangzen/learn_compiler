# Research: sources/rust/tests/run-make/run-in-tmpdir-self-test/rmake.rs

## Purpose
It drives `run-in-tmpdir-self-test` with `run`, `ar`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 38 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `main`.
- Imports or extern crates visible in the file: `std::fs`, `std::path::PathBuf`, `run_make_support::{cwd, run_in_tmpdir}`.
- Macro invocations visible in the file include `assert_ne!`, `assert!`, `assert_eq!`.

## Control Flow
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Rust imports/extern crates: `std::fs`, `std::path::PathBuf`, `run_make_support::{cwd, run_in_tmpdir}`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.

## Integration Points
- This file is the orchestration point for `run-in-tmpdir-self-test` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.

## Test/Build Signals
- The run-make harness itself is the test signal; success means the scripted commands completed as expected.
