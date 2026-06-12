# Research: sources/rust/tests/run-make/staticlib-dylib-linkage/rmake.rs

## Purpose
It drives `staticlib-dylib-linkage` with `rustc`, `cc`, `run`, `ar`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 36 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `main`.
- Imports or extern crates visible in the file: `run_make_support::{cc, is_windows_msvc, regex, run, rustc, static_lib_name}`.

## Control Flow
- The harness issues helper commands in this file, notably `rustc`, `cc`, `run`, `static_lib_name`.
- Command builders are configured through chained calls such as `arg`, `input`, `run`, `crate_type`, `print`, `assert_stderr_contains`, `args`.
- The scripted flow references listed local inputs: `bar.rs`, `foo.rs`, `foo.c`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/staticlib-dylib-linkage/bar.rs`, `sources/rust/tests/run-make/staticlib-dylib-linkage/foo.rs`, `sources/rust/tests/run-make/staticlib-dylib-linkage/foo.c`.
- Rust imports/extern crates: `run_make_support::{cc, is_windows_msvc, regex, run, rustc, static_lib_name}`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustc`.
- Tool dependency signaled in source text: `cc`.

## Integration Points
- This file is the orchestration point for `staticlib-dylib-linkage` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.
- It names listed sibling inputs including `bar.rs`, `foo.rs`, `foo.c`.
- It participates in linker selection or link-artifact validation.
- It is part of a WebAssembly-oriented run-make scenario where object sections, imports, or exports are inspected.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.
- Target/platform conditionals or explicit target choices can make the test behave differently across builders.
- String-matching assertions may need updates when compiler or rustdoc messages change without semantic regressions.

## Test/Build Signals
- Build/test signals are the explicit command invocations `rustc`, `cc`, `run`, `static_lib_name` and their configured expectations.
- The source contains `assert_stderr_contains`, indicating output, exit-status, failure-mode, or filecheck validation.
- The source contains `run()`, indicating output, exit-status, failure-mode, or filecheck validation.
