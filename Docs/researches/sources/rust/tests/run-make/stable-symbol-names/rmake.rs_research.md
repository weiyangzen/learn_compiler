# Research: sources/rust/tests/run-make/stable-symbol-names/rmake.rs

## Purpose
It drives `stable-symbol-names` with `rustc`, `run`, `llvm_readobj`, `ar`, `diff`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 70 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `main`, `process_symbols`.
- Named types/constants/statics include `LEGACY_PATTERN`, `V0_PATTERN`.
- Imports or extern crates visible in the file: `std::collections::HashSet`, `run_make_support::{llvm_readobj, regex, rfs, rust_lib_name, rustc}`.
- Compiler/test-facing attributes include `track_caller`.
- Macro invocations visible in the file include `assert_eq!`, `excluded!`.

## Control Flow
- The harness issues helper commands in this file, notably `rustc`, `run`, `llvm_readobj`.
- Command builders are configured through chained calls such as `input`, `run`.
- The scripted flow references listed local inputs: `stable-symbol-names1.rs`, `stable-symbol-names2.rs`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/stable-symbol-names/stable-symbol-names1.rs`, `sources/rust/tests/run-make/stable-symbol-names/stable-symbol-names2.rs`.
- Rust imports/extern crates: `std::collections::HashSet`, `run_make_support::{llvm_readobj, regex, rfs, rust_lib_name, rustc}`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustc`.
- Compiler behavior is influenced by attributes such as `track_caller`.

## Integration Points
- This file is the orchestration point for `stable-symbol-names` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.
- It names listed sibling inputs including `stable-symbol-names1.rs`, `stable-symbol-names2.rs`.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.
- Target/platform conditionals or explicit target choices can make the test behave differently across builders.
- String-matching assertions may need updates when compiler or rustdoc messages change without semantic regressions.

## Test/Build Signals
- Build/test signals are the explicit command invocations `rustc`, `run`, `llvm_readobj` and their configured expectations.
- The source contains `run()`, indicating output, exit-status, failure-mode, or filecheck validation.
