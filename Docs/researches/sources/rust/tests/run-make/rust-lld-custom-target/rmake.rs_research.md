# Research: sources/rust/tests/run-make/rust-lld-custom-target/rmake.rs

## Purpose
It drives `rust-lld-custom-target` with `rustc`, `cc`, `run`, `ar`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 34 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `main`.
- Imports or extern crates visible in the file: `run_make_support::linker::{assert_rustc_doesnt_use_lld, assert_rustc_uses_lld}`, `run_make_support::rustc`.

## Control Flow
- The harness issues helper commands in this file, notably `rustc`.
- Command builders are configured through chained calls such as `crate_type`, `target`, `arg`, `input`.
- The scripted flow references listed local inputs: `custom-target.json`, `lib.rs`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/rust-lld-custom-target/custom-target.json`, `sources/rust/tests/run-make/rust-lld-custom-target/lib.rs`.
- Rust imports/extern crates: `run_make_support::linker::{assert_rustc_doesnt_use_lld, assert_rustc_uses_lld}`, `run_make_support::rustc`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustc`.
- Tool dependency signaled in source text: `cc`.
- Tool dependency signaled in source text: `rust-lld`.

## Integration Points
- This file is the orchestration point for `rust-lld-custom-target` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.
- It names listed sibling inputs including `custom-target.json`, `lib.rs`.
- It participates in linker selection or link-artifact validation.
- It also touches custom target or target-spec validation paths.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.
- Target/platform conditionals or explicit target choices can make the test behave differently across builders.

## Test/Build Signals
- Build/test signals are the explicit command invocations `rustc` and their configured expectations.
