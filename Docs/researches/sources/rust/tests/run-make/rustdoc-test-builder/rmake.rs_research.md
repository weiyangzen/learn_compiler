# Research: sources/rust/tests/run-make/rustdoc-test-builder/rmake.rs

## Purpose
It drives `rustdoc-test-builder` with `rustc`, `rustdoc`, `cc`, `run`, `ar`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 61 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `main`.
- Imports or extern crates visible in the file: `run_make_support::{bare_rustc, path, rfs, rustc_path, rustdoc, target}`.
- Macro invocations visible in the file include `assert!`.

## Control Flow
- The harness issues helper commands in this file, notably `rustdoc`, `run`, `run_fail`.
- Command builders are configured through chained calls such as `input`, `arg`, `run_fail`, `assert_stdout_contains`, `output`, `run`, `env`.
- The scripted flow references listed local inputs: `foo.rs`, `builder.rs`, `doctest.rs`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/rustdoc-test-builder/foo.rs`, `sources/rust/tests/run-make/rustdoc-test-builder/builder.rs`, `sources/rust/tests/run-make/rustdoc-test-builder/doctest.rs`.
- Rust imports/extern crates: `run_make_support::{bare_rustc, path, rfs, rustc_path, rustdoc, target}`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustc`.
- Tool dependency signaled in source text: `rustdoc`.
- Tool dependency signaled in source text: `cc`.

## Integration Points
- This file is the orchestration point for `rustdoc-test-builder` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.
- It names listed sibling inputs including `foo.rs`, `builder.rs`, `doctest.rs`.
- It participates in rustdoc output, doctest, JSON, scrape-examples, or dep-info validation.
- It is part of a WebAssembly-oriented run-make scenario where object sections, imports, or exports are inspected.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.
- Target/platform conditionals or explicit target choices can make the test behave differently across builders.
- String-matching assertions may need updates when compiler or rustdoc messages change without semantic regressions.

## Test/Build Signals
- Build/test signals are the explicit command invocations `rustdoc`, `run`, `run_fail` and their configured expectations.
- The source contains `assert_stdout_contains`, indicating output, exit-status, failure-mode, or filecheck validation.
- The source contains `run_fail`, indicating output, exit-status, failure-mode, or filecheck validation.
- The source contains `run()`, indicating output, exit-status, failure-mode, or filecheck validation.
