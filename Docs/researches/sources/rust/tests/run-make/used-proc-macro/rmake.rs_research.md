# Research: sources/rust/tests/run-make/used-proc-macro/rmake.rs

## Purpose
It drives `used-proc-macro` with `rustc`, `run`, `llvm_readobj`, `ar`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 18 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `main`.
- Imports or extern crates visible in the file: `run_make_support::{dynamic_lib_name, llvm_readobj, rustc}`.
- Compiler/test-facing attributes include `used`.

## Control Flow
- The harness issues helper commands in this file, notably `rustc`, `run`, `llvm_readobj`, `dynamic_lib_name`.
- Command builders are configured through chained calls such as `input`, `run`, `arg`, `assert_stdout_contains`.
- The scripted flow references listed local inputs: `dep.rs`, `proc_macro.rs`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/used-proc-macro/dep.rs`, `sources/rust/tests/run-make/used-proc-macro/proc_macro.rs`.
- Rust imports/extern crates: `run_make_support::{dynamic_lib_name, llvm_readobj, rustc}`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustc`.
- Tool dependency signaled in source text: `llvm-readobj`.
- Compiler behavior is influenced by attributes such as `used`.

## Integration Points
- This file is the orchestration point for `used-proc-macro` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.
- It names listed sibling inputs including `dep.rs`, `proc_macro.rs`.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.
- Target/platform conditionals or explicit target choices can make the test behave differently across builders.
- String-matching assertions may need updates when compiler or rustdoc messages change without semantic regressions.

## Test/Build Signals
- Build/test signals are the explicit command invocations `rustc`, `run`, `llvm_readobj`, `dynamic_lib_name` and their configured expectations.
- The source contains `assert_stdout_contains`, indicating output, exit-status, failure-mode, or filecheck validation.
- The source contains `run()`, indicating output, exit-status, failure-mode, or filecheck validation.
