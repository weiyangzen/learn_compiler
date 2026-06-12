# Research: sources/rust/tests/run-make/wasm-panic-small/rmake.rs

## Purpose
It drives `wasm-panic-small` with `rustc`, `run`, `ar`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 28 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `main`, `test`.
- Imports or extern crates visible in the file: `run_make_support::{rfs, rustc}`.
- Macro invocations visible in the file include `eprintln!`, `println!`, `assert!`.

## Control Flow
- The harness issues helper commands in this file, notably `rustc`, `run`.
- Command builders are configured through chained calls such as `input`, `target`, `arg`, `opt`, `cfg`, `run`.
- The scripted flow references listed local inputs: `foo.rs`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/wasm-panic-small/foo.rs`.
- Rust imports/extern crates: `run_make_support::{rfs, rustc}`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustc`.

## Integration Points
- This file is the orchestration point for `wasm-panic-small` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.
- It names listed sibling inputs including `foo.rs`.
- It is part of a WebAssembly-oriented run-make scenario where object sections, imports, or exports are inspected.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.
- Target/platform conditionals or explicit target choices can make the test behave differently across builders.

## Test/Build Signals
- Build/test signals are the explicit command invocations `rustc`, `run` and their configured expectations.
- The source contains `run()`, indicating output, exit-status, failure-mode, or filecheck validation.
