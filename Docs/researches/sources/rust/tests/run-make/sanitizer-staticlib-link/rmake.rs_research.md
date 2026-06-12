# Research: sources/rust/tests/run-make/sanitizer-staticlib-link/rmake.rs

## Purpose
It drives `sanitizer-staticlib-link` with `rustc`, `cc`, `run`, `ar`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 28 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `main`.
- Imports or extern crates visible in the file: `run_make_support::{cc, extra_c_flags, extra_cxx_flags, run_fail, rustc, static_lib_name}`.

## Control Flow
- The harness issues helper commands in this file, notably `rustc`, `cc`, `run`, `run_fail`, `static_lib_name`.
- Command builders are configured through chained calls such as `arg`, `crate_type`, `input`, `run`, `args`, `run_fail`, `assert_stderr_contains`.
- The scripted flow references listed local inputs: `library.rs`, `program.c`, `program.rs`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/sanitizer-staticlib-link/library.rs`, `sources/rust/tests/run-make/sanitizer-staticlib-link/program.c`, `sources/rust/tests/run-make/sanitizer-staticlib-link/program.rs`.
- Rust imports/extern crates: `run_make_support::{cc, extra_c_flags, extra_cxx_flags, run_fail, rustc, static_lib_name}`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustc`.
- Tool dependency signaled in source text: `cc`.

## Integration Points
- This file is the orchestration point for `sanitizer-staticlib-link` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.
- It names listed sibling inputs including `library.rs`, `program.c`, `program.rs`.
- It participates in linker selection or link-artifact validation.
- It is tied to sanitizer link/runtime coverage.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.
- String-matching assertions may need updates when compiler or rustdoc messages change without semantic regressions.

## Test/Build Signals
- Build/test signals are the explicit command invocations `rustc`, `cc`, `run`, `run_fail`, `static_lib_name` and their configured expectations.
- The source contains `assert_stderr_contains`, indicating output, exit-status, failure-mode, or filecheck validation.
- The source contains `run_fail`, indicating output, exit-status, failure-mode, or filecheck validation.
- The source contains `run()`, indicating output, exit-status, failure-mode, or filecheck validation.
