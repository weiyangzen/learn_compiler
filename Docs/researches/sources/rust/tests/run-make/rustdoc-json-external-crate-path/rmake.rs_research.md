# Research: sources/rust/tests/run-make/rustdoc-json-external-crate-path/rmake.rs

## Purpose
It drives `rustdoc-json-external-crate-path` with `rustc`, `rustdoc`, `run`, `ar`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 89 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `canonicalize`, `main`.
- Imports or extern crates visible in the file: `std::path`, `run_make_support::rustdoc_json_types::{Crate, ItemEnum, Path, Type, TypeAlias}`, `run_make_support::{cwd, rfs, rust_lib_name, rustc, rustdoc, serde_json}`.
- Compiler/test-facing attributes include `track_caller`.
- Macro invocations visible in the file include `panic!`, `assert_eq!`.

## Control Flow
- The harness issues helper commands in this file, notably `rustc`, `rustdoc`, `run`.
- Command builders are configured through chained calls such as `input`, `edition`, `crate_type`, `run`, `extern_`, `library_search_path`, `arg`.
- The scripted flow references listed local inputs: `trans_dep.rs`, `dep.rs`, `entry.rs`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/rustdoc-json-external-crate-path/trans_dep.rs`, `sources/rust/tests/run-make/rustdoc-json-external-crate-path/dep.rs`, `sources/rust/tests/run-make/rustdoc-json-external-crate-path/entry.rs`.
- Rust imports/extern crates: `std::path`, `run_make_support::rustdoc_json_types::{Crate, ItemEnum, Path, Type, TypeAlias}`, `run_make_support::{cwd, rfs, rust_lib_name, rustc, rustdoc, serde_json}`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustc`.
- Tool dependency signaled in source text: `rustdoc`.
- Compiler behavior is influenced by attributes such as `track_caller`.

## Integration Points
- This file is the orchestration point for `rustdoc-json-external-crate-path` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.
- It names listed sibling inputs including `trans_dep.rs`, `dep.rs`, `entry.rs`.
- It participates in rustdoc output, doctest, JSON, scrape-examples, or dep-info validation.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.

## Test/Build Signals
- Build/test signals are the explicit command invocations `rustc`, `rustdoc`, `run` and their configured expectations.
- The source contains `run()`, indicating output, exit-status, failure-mode, or filecheck validation.
