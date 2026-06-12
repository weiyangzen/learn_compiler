# Research: sources/rust/tests/run-make/rustc-macro-dep-files/rmake.rs

## Purpose
It drives `rustc-macro-dep-files` with `rustc`, `run`, `ar`, `diff`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 18 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `main`.
- Imports or extern crates visible in the file: `run_make_support::{diff, rustc, target}`.

## Control Flow
- The harness issues helper commands in this file, notably `rustc`, `run`, `diff`.
- Command builders are configured through chained calls such as `input`, `run`, `emit`.
- The scripted flow references listed local inputs: `foo.rs`, `bar.rs`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/rustc-macro-dep-files/foo.rs`, `sources/rust/tests/run-make/rustc-macro-dep-files/bar.rs`.
- Rust imports/extern crates: `run_make_support::{diff, rustc, target}`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustc`.

## Integration Points
- This file is the orchestration point for `rustc-macro-dep-files` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.
- It names listed sibling inputs including `foo.rs`, `bar.rs`.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.
- Target/platform conditionals or explicit target choices can make the test behave differently across builders.

## Test/Build Signals
- Build/test signals are the explicit command invocations `rustc`, `run`, `diff` and their configured expectations.
- The source contains `run()`, indicating output, exit-status, failure-mode, or filecheck validation.
