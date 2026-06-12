# Research: sources/rust/tests/run-make/wasm-symbols-different-module/rmake.rs

## Purpose
It drives `wasm-symbols-different-module` with `rustc`, `run`, `ar`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 50 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `main`, `test_file`, `test`.
- Imports or extern crates visible in the file: `std::collections::{HashMap, HashSet}`, `std::path::Path`, `run_make_support::{rfs, rustc, wasmparser}`.
- Macro invocations visible in the file include `println!`, `eprintln!`, `assert_eq!`, `assert!`.

## Control Flow
- The harness issues helper commands in this file, notably `rustc`, `run`.
- Command builders are configured through chained calls such as `input`, `target`, `args`, `run`.
- The scripted flow references listed local inputs: `foo.rs`, `bar.rs`, `baz.rs`, `log.rs`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/wasm-symbols-different-module/foo.rs`, `sources/rust/tests/run-make/wasm-symbols-different-module/bar.rs`, `sources/rust/tests/run-make/wasm-symbols-different-module/baz.rs`, `sources/rust/tests/run-make/wasm-symbols-different-module/log.rs`.
- Rust imports/extern crates: `std::collections::{HashMap, HashSet}`, `std::path::Path`, `run_make_support::{rfs, rustc, wasmparser}`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustc`.

## Integration Points
- This file is the orchestration point for `wasm-symbols-different-module` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.
- It names listed sibling inputs including `foo.rs`, `bar.rs`, `baz.rs`, `log.rs`.
- It is part of a WebAssembly-oriented run-make scenario where object sections, imports, or exports are inspected.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.
- Target/platform conditionals or explicit target choices can make the test behave differently across builders.
- String-matching assertions may need updates when compiler or rustdoc messages change without semantic regressions.

## Test/Build Signals
- Build/test signals are the explicit command invocations `rustc`, `run` and their configured expectations.
- The source contains `run()`, indicating output, exit-status, failure-mode, or filecheck validation.
