# Research: sources/rust/tests/run-make/static-pie/rmake.rs

## Purpose
It drives `static-pie` with `rustc`, `cc`, `run`, `llvm_readobj`, `ar`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 70 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `ok_compiler_version`, `test`, `main`.
- Named types/constants/statics include `GCC_VERSION`, `CLANG_VERSION`.
- Imports or extern crates visible in the file: `std::process::Command`, `run_make_support::regex::Regex`, `run_make_support::{cmd, llvm_readobj, run_with_args, rustc, target}`.
- Macro invocations visible in the file include `panic!`, `eprintln!`.

## Control Flow
- The harness issues helper commands in this file, notably `rustc`, `run`, `llvm_readobj`.
- Command builders are configured through chained calls such as `stdin_buf`, `arg`, `run`, `input`, `linker`, `assert_stdout_contains`.
- The scripted flow references listed local inputs: `test-aslr.rs`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/static-pie/test-aslr.rs`.
- Rust imports/extern crates: `std::process::Command`, `run_make_support::regex::Regex`, `run_make_support::{cmd, llvm_readobj, run_with_args, rustc, target}`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustc`.
- Tool dependency signaled in source text: `cc`.

## Integration Points
- This file is the orchestration point for `static-pie` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.
- It names listed sibling inputs including `test-aslr.rs`.
- It participates in linker selection or link-artifact validation.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.
- Target/platform conditionals or explicit target choices can make the test behave differently across builders.
- String-matching assertions may need updates when compiler or rustdoc messages change without semantic regressions.

## Test/Build Signals
- Build/test signals are the explicit command invocations `rustc`, `run`, `llvm_readobj` and their configured expectations.
- The source contains `assert_stdout_contains`, indicating output, exit-status, failure-mode, or filecheck validation.
- The source contains `run()`, indicating output, exit-status, failure-mode, or filecheck validation.
