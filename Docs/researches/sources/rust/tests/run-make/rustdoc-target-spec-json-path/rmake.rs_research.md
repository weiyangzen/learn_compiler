# Research: sources/rust/tests/run-make/rustdoc-target-spec-json-path/rmake.rs

## Purpose
It drives `rustdoc-target-spec-json-path` with `rustc`, `rustdoc`, `run`, `ar`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 21 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `main`.
- Imports or extern crates visible in the file: `run_make_support::{cwd, rustc, rustdoc}`.

## Control Flow
- The harness issues helper commands in this file, notably `rustc`, `rustdoc`, `run`.
- Command builders are configured through chained calls such as `arg`, `crate_type`, `input`, `target`, `run`, `out_dir`, `library_search_path`.
- The scripted flow references listed local inputs: `dummy_core.rs`, `target.json`, `my_crate.rs`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/rustdoc-target-spec-json-path/dummy_core.rs`, `sources/rust/tests/run-make/rustdoc-target-spec-json-path/target.json`, `sources/rust/tests/run-make/rustdoc-target-spec-json-path/my_crate.rs`.
- Rust imports/extern crates: `run_make_support::{cwd, rustc, rustdoc}`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustc`.
- Tool dependency signaled in source text: `rustdoc`.

## Integration Points
- This file is the orchestration point for `rustdoc-target-spec-json-path` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.
- It names listed sibling inputs including `dummy_core.rs`, `target.json`, `my_crate.rs`.
- It participates in rustdoc output, doctest, JSON, scrape-examples, or dep-info validation.
- It also touches custom target or target-spec validation paths.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.
- Target/platform conditionals or explicit target choices can make the test behave differently across builders.

## Test/Build Signals
- Build/test signals are the explicit command invocations `rustc`, `rustdoc`, `run` and their configured expectations.
- The source contains `run()`, indicating output, exit-status, failure-mode, or filecheck validation.
