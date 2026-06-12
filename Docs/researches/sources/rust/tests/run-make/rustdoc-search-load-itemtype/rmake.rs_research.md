# Research: sources/rust/tests/run-make/rustdoc-search-load-itemtype/rmake.rs

## Purpose
It drives `rustdoc-search-load-itemtype` with `rustdoc`, `cc`, `run`, `ar`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 21 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `main`.
- Imports or extern crates visible in the file: `std::path::Path`, `run_make_support::{htmldocck, rfs, rustdoc, source_root}`.

## Control Flow
- The harness issues helper commands in this file, notably `rustdoc`, `run`.
- Command builders are configured through chained calls such as `out_dir`, `input`, `run`, `arg`.
- The scripted flow references listed local inputs: `foo.rs`, `bar.rs`, `baz.rs`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/rustdoc-search-load-itemtype/foo.rs`, `sources/rust/tests/run-make/rustdoc-search-load-itemtype/bar.rs`, `sources/rust/tests/run-make/rustdoc-search-load-itemtype/baz.rs`.
- Rust imports/extern crates: `std::path::Path`, `run_make_support::{htmldocck, rfs, rustdoc, source_root}`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustdoc`.
- Tool dependency signaled in source text: `cc`.

## Integration Points
- This file is the orchestration point for `rustdoc-search-load-itemtype` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.
- It names listed sibling inputs including `foo.rs`, `bar.rs`, `baz.rs`.
- It participates in rustdoc output, doctest, JSON, scrape-examples, or dep-info validation.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.

## Test/Build Signals
- Build/test signals are the explicit command invocations `rustdoc`, `run` and their configured expectations.
- The source contains `run()`, indicating output, exit-status, failure-mode, or filecheck validation.
