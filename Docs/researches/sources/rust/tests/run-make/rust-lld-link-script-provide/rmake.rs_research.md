# Research: sources/rust/tests/run-make/rust-lld-link-script-provide/rmake.rs

## Purpose
It drives `rust-lld-link-script-provide` with `rustc`, `cc`, `run`, `ar`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 18 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `main`.
- Imports or extern crates visible in the file: `run_make_support::rustc`.

## Control Flow
- The harness issues helper commands in this file, notably `rustc`, `run`.
- Command builders are configured through chained calls such as `input`, `arg`, `link_arg`, `run`.
- The scripted flow references listed local inputs: `main.rs`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/rust-lld-link-script-provide/main.rs`.
- Rust imports/extern crates: `run_make_support::rustc`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustc`.
- Tool dependency signaled in source text: `cc`.
- Tool dependency signaled in source text: `rust-lld`.

## Integration Points
- This file is the orchestration point for `rust-lld-link-script-provide` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.
- It names listed sibling inputs including `main.rs`.
- It participates in linker selection or link-artifact validation.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.
- Target/platform conditionals or explicit target choices can make the test behave differently across builders.

## Test/Build Signals
- Build/test signals are the explicit command invocations `rustc`, `run` and their configured expectations.
- The source contains `run()`, indicating output, exit-status, failure-mode, or filecheck validation.
