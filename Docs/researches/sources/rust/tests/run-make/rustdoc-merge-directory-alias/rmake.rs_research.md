# Research: sources/rust/tests/run-make/rustdoc-merge-directory-alias/rmake.rs

## Purpose
It drives `rustdoc-merge-directory-alias` with `rustdoc`, `cc`, `run`, `ar`, `diff`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 88 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `main`.
- Imports or extern crates visible in the file: `run_make_support::{htmldocck, path, rustdoc}`.
- Macro invocations visible in the file include `format!`, `assert!`.

## Control Flow
- The harness issues helper commands in this file, notably `rustdoc`, `run`.
- Command builders are configured through chained calls such as `input`, `out_dir`, `arg`, `run`, `assert_stderr_not_contains`.
- The scripted flow references listed local inputs: `dep1.rs`, `dep2.rs`, `dep_missing.rs`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/rustdoc-merge-directory-alias/dep1.rs`, `sources/rust/tests/run-make/rustdoc-merge-directory-alias/dep2.rs`, `sources/rust/tests/run-make/rustdoc-merge-directory-alias/dep_missing.rs`.
- Rust imports/extern crates: `run_make_support::{htmldocck, path, rustdoc}`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustdoc`.
- Tool dependency signaled in source text: `cc`.

## Integration Points
- This file is the orchestration point for `rustdoc-merge-directory-alias` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.
- It names listed sibling inputs including `dep1.rs`, `dep2.rs`, `dep_missing.rs`.
- It participates in rustdoc output, doctest, JSON, scrape-examples, or dep-info validation.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.
- Target/platform conditionals or explicit target choices can make the test behave differently across builders.
- String-matching assertions may need updates when compiler or rustdoc messages change without semantic regressions.

## Test/Build Signals
- Build/test signals are the explicit command invocations `rustdoc`, `run` and their configured expectations.
- The source contains `assert_stderr_not_contains`, indicating output, exit-status, failure-mode, or filecheck validation.
- The source contains `run()`, indicating output, exit-status, failure-mode, or filecheck validation.
