# Research: sources/rust/tests/run-make/target-specs/rmake.rs

## Purpose
It drives `target-specs` with `rustc`, `cc`, `run`, `ar`, `diff`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 99 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `main`.
- Imports or extern crates visible in the file: `run_make_support::{diff, rfs, rustc}`.

## Control Flow
- The harness issues helper commands in this file, notably `rustc`, `run`, `run_fail`, `diff`.
- Command builders are configured through chained calls such as `input`, `target`, `run_fail`, `assert_stderr_contains`, `arg`, `crate_type`, `emit`, `env`, `run`, `print`.
- The scripted flow references listed local inputs: `foo.rs`, `my-invalid-platform.json`, `my-incomplete-platform.json`, `my-awesome-platform.json`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/target-specs/foo.rs`, `sources/rust/tests/run-make/target-specs/my-invalid-platform.json`, `sources/rust/tests/run-make/target-specs/my-incomplete-platform.json`, `sources/rust/tests/run-make/target-specs/my-awesome-platform.json`.
- Rust imports/extern crates: `run_make_support::{diff, rfs, rustc}`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustc`.
- Tool dependency signaled in source text: `cc`.

## Integration Points
- This file is the orchestration point for `target-specs` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.
- It names listed sibling inputs including `foo.rs`, `my-invalid-platform.json`, `my-incomplete-platform.json`, `my-awesome-platform.json`.
- It also touches custom target or target-spec validation paths.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.
- Target/platform conditionals or explicit target choices can make the test behave differently across builders.
- String-matching assertions may need updates when compiler or rustdoc messages change without semantic regressions.

## Test/Build Signals
- Build/test signals are the explicit command invocations `rustc`, `run`, `run_fail`, `diff` and their configured expectations.
- The source contains `assert_stderr_contains`, indicating output, exit-status, failure-mode, or filecheck validation.
- The source contains `run_fail`, indicating output, exit-status, failure-mode, or filecheck validation.
- The source contains `run()`, indicating output, exit-status, failure-mode, or filecheck validation.
