# Research: sources/rust/tests/run-make/strip/rmake.rs

## Purpose
It drives `strip` with `rustc`, `run`, `ar`, `nm`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 43 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `main`.
- Imports or extern crates visible in the file: `run_make_support::{bin_name, is_darwin, llvm_dwarfdump, llvm_nm, rustc}`.

## Control Flow
- The harness issues helper commands in this file, notably `rustc`, `run`, `llvm_nm`, `bin_name`.
- Command builders are configured through chained calls such as `arg`, `run`, `input`, `assert_stdout_contains`, `assert_stderr_not_contains`.
- The scripted flow references listed local inputs: `hello.rs`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/strip/hello.rs`.
- Rust imports/extern crates: `run_make_support::{bin_name, is_darwin, llvm_dwarfdump, llvm_nm, rustc}`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustc`.

## Integration Points
- This file is the orchestration point for `strip` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.
- It names listed sibling inputs including `hello.rs`.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.
- Target/platform conditionals or explicit target choices can make the test behave differently across builders.
- String-matching assertions may need updates when compiler or rustdoc messages change without semantic regressions.

## Test/Build Signals
- Build/test signals are the explicit command invocations `rustc`, `run`, `llvm_nm`, `bin_name` and their configured expectations.
- The source contains `assert_stdout_contains`, indicating output, exit-status, failure-mode, or filecheck validation.
- The source contains `assert_stderr_not_contains`, indicating output, exit-status, failure-mode, or filecheck validation.
- The source contains `run()`, indicating output, exit-status, failure-mode, or filecheck validation.
