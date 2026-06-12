# Research: sources/rust/tests/run-make/wasm-spurious-import/rmake.rs

## Purpose
It drives `wasm-spurious-import` with `rustc`, `run`, `ar`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 31 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `main`.
- Imports or extern crates visible in the file: `std::collections::HashMap`, `run_make_support::{rfs, rustc, wasmparser}`.
- Macro invocations visible in the file include `assert!`.

## Control Flow
- The harness issues helper commands in this file, notably `rustc`, `run`.
- Command builders are configured through chained calls such as `input`, `target`, `arg`, `run`.
- The scripted flow references listed local inputs: `main.rs`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/wasm-spurious-import/main.rs`.
- Rust imports/extern crates: `std::collections::HashMap`, `run_make_support::{rfs, rustc, wasmparser}`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustc`.

## Integration Points
- This file is the orchestration point for `wasm-spurious-import` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.
- It names listed sibling inputs including `main.rs`.
- It is part of a WebAssembly-oriented run-make scenario where object sections, imports, or exports are inspected.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.
- Target/platform conditionals or explicit target choices can make the test behave differently across builders.

## Test/Build Signals
- Build/test signals are the explicit command invocations `rustc`, `run` and their configured expectations.
- The source contains `run()`, indicating output, exit-status, failure-mode, or filecheck validation.
