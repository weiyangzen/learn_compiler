# Research: sources/rust/tests/run-make/wasm-export-all-symbols/rmake.rs

## Purpose
It drives `wasm-export-all-symbols` with `rustc`, `run`, `ar`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 55 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `main`, `test`, `verify_exports`.
- Imports or extern crates visible in the file: `std::collections::HashMap`, `std::path::Path`, `run_make_support::{rfs, rustc, wasmparser}`, `wasmparser::ExternalKind::*`.
- Macro invocations visible in the file include `eprintln!`, `println!`, `assert_eq!`.

## Control Flow
- The harness issues helper commands in this file, notably `rustc`, `run`.
- Command builders are configured through chained calls such as `input`, `target`, `args`, `run`.
- The scripted flow references listed local inputs: `bar.rs`, `foo.rs`, `main.rs`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/wasm-export-all-symbols/bar.rs`, `sources/rust/tests/run-make/wasm-export-all-symbols/foo.rs`, `sources/rust/tests/run-make/wasm-export-all-symbols/main.rs`.
- Rust imports/extern crates: `std::collections::HashMap`, `std::path::Path`, `run_make_support::{rfs, rustc, wasmparser}`, `wasmparser::ExternalKind::*`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustc`.

## Integration Points
- This file is the orchestration point for `wasm-export-all-symbols` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.
- It names listed sibling inputs including `bar.rs`, `foo.rs`, `main.rs`.
- It is part of a WebAssembly-oriented run-make scenario where object sections, imports, or exports are inspected.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.
- Target/platform conditionals or explicit target choices can make the test behave differently across builders.

## Test/Build Signals
- Build/test signals are the explicit command invocations `rustc`, `run` and their configured expectations.
- The source contains `run()`, indicating output, exit-status, failure-mode, or filecheck validation.
