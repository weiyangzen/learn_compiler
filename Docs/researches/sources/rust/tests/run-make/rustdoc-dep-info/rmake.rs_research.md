# Research: sources/rust/tests/run-make/rustdoc-dep-info/rmake.rs

## Purpose
It drives `rustdoc-dep-info` with `rustc`, `rustdoc`, `run`, `ar`, `diff`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 134 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `main`.
- Imports or extern crates visible in the file: `run_make_support::assertion_helpers::{assert_contains, assert_not_contains}`, `run_make_support::{path, rfs, rustdoc}`.
- Macro invocations visible in the file include `assert!`.

## Control Flow
- The harness issues helper commands in this file, notably `rustdoc`, `run`.
- Command builders are configured through chained calls such as `input`, `arg`, `emit`, `run`.
- The scripted flow references listed local inputs: `lib.rs`, `bar.rs`, `foo.rs`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/rustdoc-dep-info/lib.rs`, `sources/rust/tests/run-make/rustdoc-dep-info/bar.rs`, `sources/rust/tests/run-make/rustdoc-dep-info/foo.rs`.
- Rust imports/extern crates: `run_make_support::assertion_helpers::{assert_contains, assert_not_contains}`, `run_make_support::{path, rfs, rustdoc}`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustc`.
- Tool dependency signaled in source text: `rustdoc`.

## Integration Points
- This file is the orchestration point for `rustdoc-dep-info` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.
- It names listed sibling inputs including `lib.rs`, `bar.rs`, `foo.rs`.
- It participates in rustdoc output, doctest, JSON, scrape-examples, or dep-info validation.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.
- Target/platform conditionals or explicit target choices can make the test behave differently across builders.
- String-matching assertions may need updates when compiler or rustdoc messages change without semantic regressions.

## Test/Build Signals
- Build/test signals are the explicit command invocations `rustdoc`, `run` and their configured expectations.
- The source contains `run()`, indicating output, exit-status, failure-mode, or filecheck validation.
