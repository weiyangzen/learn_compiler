# Research: sources/rust/tests/run-make/type-mismatch-same-crate-name/rmake.rs

## Purpose
It drives `type-mismatch-same-crate-name` with `rustc`, `cc`, `run`, `ar`, `diff`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 31 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `main`.
- Imports or extern crates visible in the file: `run_make_support::{rust_lib_name, rustc}`.

## Control Flow
- The harness issues helper commands in this file, notably `rustc`, `run`, `run_fail`.
- Command builders are configured through chained calls such as `crate_type`, `input`, `metadata`, `run`, `extern_`, `run_fail`, `assert_stderr_contains`.
- The scripted flow references listed local inputs: `crateA.rs`, `crateB.rs`, `crateC.rs`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/type-mismatch-same-crate-name/crateA.rs`, `sources/rust/tests/run-make/type-mismatch-same-crate-name/crateB.rs`, `sources/rust/tests/run-make/type-mismatch-same-crate-name/crateC.rs`.
- Rust imports/extern crates: `run_make_support::{rust_lib_name, rustc}`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustc`.
- Tool dependency signaled in source text: `cc`.

## Integration Points
- This file is the orchestration point for `type-mismatch-same-crate-name` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.
- It names listed sibling inputs including `crateA.rs`, `crateB.rs`, `crateC.rs`.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.
- Target/platform conditionals or explicit target choices can make the test behave differently across builders.
- String-matching assertions may need updates when compiler or rustdoc messages change without semantic regressions.

## Test/Build Signals
- Build/test signals are the explicit command invocations `rustc`, `run`, `run_fail` and their configured expectations.
- The source contains `assert_stderr_contains`, indicating output, exit-status, failure-mode, or filecheck validation.
- The source contains `run_fail`, indicating output, exit-status, failure-mode, or filecheck validation.
- The source contains `run()`, indicating output, exit-status, failure-mode, or filecheck validation.
