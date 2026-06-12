# Research: sources/rust/tests/run-make/rmeta-preferred/rmake.rs

## Purpose
It drives `rmeta-preferred` with `rustc`, `run`, `ar`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 18 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `main`.
- Imports or extern crates visible in the file: `run_make_support::{invalid_utf8_contains, invalid_utf8_not_contains, rustc}`.

## Control Flow
- The harness issues helper commands in this file, notably `rustc`, `run`.
- Command builders are configured through chained calls such as `input`, `crate_type`, `emit`, `run`, `arg`.
- The scripted flow references listed local inputs: `rmeta_aux.rs`, `lib.rs`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/rmeta-preferred/rmeta_aux.rs`, `sources/rust/tests/run-make/rmeta-preferred/lib.rs`.
- Rust imports/extern crates: `run_make_support::{invalid_utf8_contains, invalid_utf8_not_contains, rustc}`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustc`.

## Integration Points
- This file is the orchestration point for `rmeta-preferred` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.
- It names listed sibling inputs including `rmeta_aux.rs`, `lib.rs`.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.
- String-matching assertions may need updates when compiler or rustdoc messages change without semantic regressions.

## Test/Build Signals
- Build/test signals are the explicit command invocations `rustc`, `run` and their configured expectations.
- The source contains `run()`, indicating output, exit-status, failure-mode, or filecheck validation.
